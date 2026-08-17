# 設計書: 戦略ウォーゲーム「彼我」無料公開版（検証装置化）

ステータス: 有効（01_prd.md rev2 承認済・2026-08-13。rev2.1はqa指摘に基づく整合修正で承認済み仕様の範囲内）
作成日: 2026-08-13 ／ 改訂日: 2026-08-13（rev2。rev2.1でENABLED判定順序をqa指摘に基づき修正）
作成: architect
前提ドキュメント: `docs/01_prd.md`（rev2）、`docs/review_codex_20260813.md`

---

## 0. 改訂点サマリー（rev1 → rev2）

- プロンプト組み立て・AI応答の検証をGASへ全面移設。ブラウザからは構造化データのみ受け付ける（Codex🔴1）
- プレイ状態をGASのCacheService（サーバー側の一時記憶。playIdキー・6時間）で管理し、ターン順序を強制、3ターン完了前の総評を拒否（🔴1）
- モデル別コール上限（resolve 150回/日・final 50回/日）、入力長上限、max_tokens固定（🔴2）
- 冪等化: playId＋turn＋種別をキーに成功応答を保存し、再送には保存済み応答を返す（🔴4）
- ログ定義改訂: start_click／accepted_start分離、final_successは検証通過時のみ、生応答・自由記述は保存しない（🔴3・🔴8・🟢3）
- surveyの確実送信・再送UI・完走者限定・1プレイ1回答、leadシート新設（🔴5・🔴7）
- 入力検証（UUID形式・type白リスト・長さ・予算）と数式注入対策（🔴6）
- ロック範囲の限定（カウンタ更新のみ。Anthropic呼び出しはロック外）、競合はbusy応答（🟡2）
- ENABLED緊急停止、Anthropic支出上限、CORS事前疎通G0、固定ケースによるモデル品質評価（🟡1・🟡5・🟡6）

rev2.1（qa指摘対応）: ENABLED判定をdoPost最前段に統一。緊急停止中は入力検証・rejectedログを含む一切の処理・シート書き込みを行わない。

rev2.2（ドキュメント同期）: 関数構成表・処理フロー・ロック方針を最終実装（admitResolve_／admitFinal_ による受理処理の原子化）と同期。qa最終判定は合格（docs/04_qa-report.md）。

## 1. 目的（なぜ作るのか・何が変わるのか）

- 「彼我」をAPIキー入力なしで誰でも遊べるようにし、12月の事業判定に耐える品質のプレイログを収集する
- APIキー・ゲームマスター指示文・プレイ進行の正しさをすべてGAS（サーバー側）が守り、ブラウザ側を信頼しない構成にする
- 悪用時のコストは「モデル別コール上限×入力長上限」とAnthropic側支出上限の二重で頭打ちにする

## 2. スコープ

### やること

- フロント `index.html` の新規作成（`reference/strategy-wargame-local.html` をコピーして改修。画面構成・シナリオ・ゲーム体験は不変）
- GAS Webアプリ `gas/code.gs` の新規作成（中継・門番・ログ記録）
- ログ用スプレッドシートの新規作成（log／survey／lead／summaryの4シート）
- 本実装前のCORS実地疎通確認（G0。使い捨ての `cors-check.html` を使用）

### やらないこと

- シナリオ・3ターン構造・UI・ゲームバランス・プロンプト文言の変更（移設のみ）
- ユーザー登録・決済・CAPTCHA・Cloudflare等の新インフラ（攻撃観測時に再検討）
- プレイヤーの自由記述・AI生応答のシート保存（プライバシー優先。PRD 7章）
- サーバー発行セッションによる個人上限の厳密化（匿名IDは近似でよい。コスト上限は別の仕組みで確定するため）
- 本格負荷試験・全ブラウザマトリクス試験（簡易並列テスト＋Chrome・スマホSafari確認で代替）
- 自動集計ダッシュボード（summaryシートに確定式を置くのみ）
- `reference/` 配下2ファイルの変更（原本として保全）

## 3. 方針（どう作るか）

### 3-1. システム構成

```
プレイヤーのブラウザ
   │  index.html（GitHub Pages。APIキー・プロンプトなし）
   │
   │ POST（構造化JSONのみ。text/plain）
   ▼
GAS Webアプリ（anyoneデプロイ）
   ├─ 門番: 緊急停止判定（最前段） → 入力検証 → 冪等チェック → レート制限 → ターン順序強制
   ├─ プロンプト組み立て（SYSTEM_PROMPT・局面・履歴はすべてGAS内）
   ├─ Anthropic API呼び出し（resolve=haiku / final=sonnet、max_tokens固定）
   ├─ AI応答のJSON抽出・スキーマ検証（失敗時は自動再試行1回）
   ├─ CacheService: プレイ状態（playIdキー・6時間）／冪等キー／完走フラグ
   ├─ Script Properties: APIキー・モデルID・上限値・日次カウンタ・ENABLED
   └─ スプレッドシート追記（log / survey。leadは手動台帳）
```

- ブラウザからAnthropicへの直接通信は行わない
- GASは常にHTTP 200で応答し、本文JSONの `ok`／`reason` で成否を表す（GASの仕様上、エラーコードを自由に返せないため）
- CacheService: GAS標準の一時記憶。キーごとに最長6時間・最大100KB。プレイは30〜45分想定のため6時間で十分

### 3-2. 影響範囲（触るファイル・触らないファイル）

| ファイル | 扱い |
|---|---|
| `index.html`（プロジェクト直下） | **新規作成**。local版のコピーに3-6の改修 |
| `gas/code.gs` | **新規作成**。TORUがGASエディタに貼り付ける単一ファイル（テスト関数含む） |
| `cors-check.html` | **一時作成**（G0疎通確認用。確認後に削除してよい） |
| `docs/03_dev-plan.md` 以降 | developer/qaが作成 |
| `reference/` 配下2ファイル | **変更禁止** |
| 既存の稼働中GAS（美桜・朝次ブリーフィング等） | **一切触らない**。新規GASプロジェクトを別に作る |

### 3-3. GAS側の設計（gas/code.gs）

#### スクリプトプロパティ

| キー | 初期値 | 補足 |
|---|---|---|
| `ANTHROPIC_API_KEY` | sk-ant-... | **本件専用に発行した**キー。TORUが手動設定。コード・リポジトリに含めない |
| `MODEL_RESOLVE` | `claude-haiku-4-5-20251001` | ターン処理用 |
| `MODEL_FINAL` | `claude-sonnet-5` | 最終総評用 |
| `SPREADSHEET_ID` | ログ用シートのID | QA検証時は検証用シートのIDを設定し、公開時に本番用へ差し替え（本番/QAデータの混在防止） |
| `ENABLED` | `true` | `false` で全リクエストを即座に断る緊急停止スイッチ |
| `LIMIT_PLAYS_TOTAL` | `50` | 全体プレイ数/日 |
| `LIMIT_PLAYS_PER_USER` | `3` | 匿名IDごとプレイ数/日 |
| `LIMIT_RESOLVE_CALLS` | `150` | resolveのAnthropic呼び出し回数/日（50プレイ×3ターン） |
| `LIMIT_FINAL_CALLS` | `50` | finalのAnthropic呼び出し回数/日 |
| `COUNTER_STATE` | （自動生成） | 日次カウンタJSON。`{"date":"2026-08-13","plays":n,"resolveCalls":n,"finalCalls":n,"users":{匿名ID:回数}}` |

- COUNTER_STATEの容量: usersは受理プレイのみ記録するため最大50件/日 ≒ 3KB弱。Script Propertiesの1値9KB制限に収まる（拒否されたリクエストの匿名IDは記録しない）
- 日付はAsia/Tokyo基準。日付が変わっていたらリセット

#### 関数構成

| 関数 | 役割 |
|---|---|
| `doGet(e)` | 疎通確認用。`higa-relay ok` を返すだけ |
| `doPost(e)` | 入口。**最前段でENABLED判定**（`false` なら入力検証・rejectedログのシート書き込みを含む一切の処理を行わず、即座に `{ok:false, reason:"disabled"}` を返す。緊急停止中はシートへの書き込みが一切発生しない）→本文サイズ上限→JSON解析→共通入力検証→`type`で分岐。異常は `{ok:false, reason:"invalid"}` 等 |
| `handleResolve_(req)` | ターン処理（下記フロー） |
| `handleFinal_(req)` | 総評処理（下記フロー） |
| `handleEvent_(req)` | フロント発イベント（start_click / error / cta）の記録 |
| `handleSurvey_(req)` | アンケート受付（完走者限定・1プレイ1回答） |
| `validate_(req)` | 入力検証（3-3「入力検証」参照）。NGは理由つきで拒否 |
| `buildResolvePrompt_(session, decision)` | local版 `callResolve`（675〜707行）のプロンプト組み立てを移植。履歴ダイジェストは `historyDigest_`（local版618〜624行を移植）を使用 |
| `buildFinalPrompt_(session)` | local版 `callFinal`（709〜728行）を移植 |
| `callAnthropic_(model, userPrompt, maxTokens)` | UrlFetchAppでAnthropic APIを呼ぶ。SYSTEM_PROMPT（local版423〜447行）はGAS内定数。max_tokensはresolve=1000／final=1600（`FINAL_MAX_TOKENS`。R1でfinalの応答がoverall・3軸コメント・kuseで長くJSON途中切れが判明したため引き上げ）。入出力トークン数・所要時間を返す |
| `parseAndValidate_(text, kind)` | AI応答のJSON抽出（local版callAPIの```json除去・{ }切り出しロジックを移植）＋スキーマ検証。kind="resolve"/"final"で必須フィールド・型・数値範囲（rev>0、share 0〜100等）を確認 |
| `admitResolve_(req, ...)` | resolveの受理判定。**単一ScriptLock区間**で冪等再確認→処理中マーカー確認→ターン順序→プレイ数上限（turn=1）→resolveコール数上限→カウンタ確定（保存1回）→セッション作成→処理中マーカー設置までを原子的に実行。ロック内はメモリ・Cache・プロパティ操作のみ。解放はfinally |
| `admitFinal_(req, ...)` | finalの受理判定。同パターンで冪等再確認→処理中マーカー確認→3ターン完了チェック（session.turn===4）→finalコール数上限→カウンタ確定→処理中マーカー設置を原子化 |
| `checkAndCountCall_(kind)` | モデル別コール数の判定・加算（AI応答不良時の自動再呼び出しで使用）。ScriptLockで保護 |
| `logEvent_(anonId, playId, event, turn, detail)` | logシートに1行追記（sanitize適用） |
| `sanitizeCell_(v)` | シートに書く文字列の先頭が `= + - @` なら `'` を前置（数式注入対策） |
| `runModelEval()` | リリース前評価用テスト関数（R1）。固定10ケースを実行し結果をログ出力 |

#### resolveの処理フロー

※ ENABLED判定はdoPost最前段で完了済み（`ENABLED=false` の場合、以下は一切実行されない。上記doPost参照）

```
1. validate_: UUID形式・turn範囲・decision構造・文字数 → NGなら reason:"invalid"（rejectedログ）
2. 冪等チェック（fast path・ロック外）: Cacheに idem_{playId}_resolve_{turn} の成功応答があれば → それを返す
3. admitResolve_（単一ScriptLock区間・数百ミリ秒）:
   冪等再確認 → 処理中マーカー proc_{playId}_resolve_{turn} 確認（あれば busy）→
   セッション取得: turn=1はセッションなしが正常→プレイ数上限判定（全体50・個人3）／
   turn≥2でセッションなし→session_expired、session.turn≠turn→invalid →
   resolveコール数上限判定（150/日。枠がなければ受理自体が不成立＝プレイ数未加算・accepted_start未記録）→
   カウンタ加算・保存（setProperty 1回で確定）→ セッション作成（turn=1）→ 処理中マーカー設置（TTL 90秒）
   ※拒否時は limit / busy / session_expired / invalid を返す（rejectedログの書き込みはロック外）
4. 受理後・ロック外: accepted_startログ（新規セッション時）→ Anthropic呼び出し（MODEL_RESOLVE）
5. parseAndValidate_ → 失敗なら自動で1回だけ再呼び出し（checkAndCountCall_で再度判定・加算）
   → それでも失敗: errorログ、reason:"error"（final同様、成功イベントは計上しない）
6. 成功: セッション更新（turn+1、履歴追記、metrics更新）→ 冪等キーに応答保存 →
   resultログ（detail: metrics・budget・model・トークン数）→ {ok:true, result:{...}} を返す
7. 処理中マーカー解除（finally）。ScriptLockはadmitResolve_内のfinallyで解放済み
```

#### finalの処理フロー

- resolveと同様（ENABLED判定はdoPost最前段で完了済み）。受理判定は `admitFinal_` が単一ScriptLock区間で実行。相違点: セッションの `turn === 4`（3ターン完了）が条件。未完了・セッションなしは拒否。モデルはMODEL_FINAL、コール上限は50/日
- 成功時: `final_done_{playId}` フラグをCacheに保存（survey受付用・TTL 6時間）、final_successログ、冪等キー保存

#### ロックの方針（🟡2）

- `LockService.getScriptLock()` を使用。ロック対象は**受理判定（admitResolve_／admitFinal_: 冪等再確認・カウンタ更新・セッション作成・処理中マーカー設置）のみ**（数百ミリ秒）。Anthropic呼び出し（10〜30秒）とシート書き込みは必ずロック外
- ロック取得失敗（待機3秒超）は `reason:"busy"`（「混み合っています。少し待って再試行してください」）。上限到達と混同させない
- 解放は必ず `finally` で行う

#### 入力検証（🔴6）

| 項目 | ルール |
|---|---|
| POST本文 | 20KB以下。JSONとして解析可能 |
| type | `resolve` / `final` / `event` / `survey` の白リスト |
| anonId / playId | UUID形式（36文字・正規表現）。それ以外は拒否 |
| turn | 1〜3の整数 |
| decision | customer / cut / strength: 各1〜500文字。budget: 固定5キー（営業・商品開発・生産設備・ブランド・EC…既存名と完全一致）・整数0〜100・合計100 |
| event | `start_click` / `error` / `cta` の白リスト。detailは1KB以下 |
| survey | answer: `yes`/`no`。email: 空か、形式検証（`xx@yy.zz`）＋254文字以下・小文字化。comment: 500文字以下 |
| シート書き込み | 未信頼文字列はすべて `sanitizeCell_` を通す |

- 検証NGは `reason:"invalid"` で拒否し、Anthropicは呼ばない。rejectedログに理由コードのみ記録（本文は記録しない）

### 3-4. スプレッドシート構成

#### シート1 `log`（1イベント1行）

| 列 | 内容 |
|---|---|
| A: timestamp | 記録日時（GAS付与・JST） |
| B: anon_id | 匿名ID |
| C: play_id | プレイID |
| D: event | 下表 |
| E: turn | 1〜3（該当なしは空） |
| F: detail | 付帯情報のJSON文字列（生応答・自由記述は入れない） |
| G: ver | アプリバージョン（GAS内定数。例 `pub-1.0`） |

| event | 記録者 | detail |
|---|---|---|
| start_click | フロント（開戦ボタン押下。失敗無視の送信） | `{ref: 流入元(document.referrer)先頭200字}` |
| accepted_start | GAS（セッション作成＝第一手受理時） | `{}` |
| result | GAS（resolve検証成功時） | `{metrics, budget, model, in_tok, out_tok}` |
| final_success | GAS（final検証成功時） | `{rank, model, in_tok, out_tok}` |
| rejected | GAS（limit・順序違反・検証NG時） | `{reason}` |
| error | フロント（エラー表示時）＋GAS（AI応答不良・内部失敗時） | `{where, message先頭200字}` |
| cta | フロント（noteクリック）＋GAS（survey受理時） | `{action:"note_click"}` / `{action:"survey", answer}` |

#### シート2 `survey`

| 列 | 内容 |
|---|---|
| A: timestamp / B: anon_id / C: play_id | 記録情報 |
| D: answer | yes / no |
| E: email | 正規化済み（空可）。sanitize適用 |
| F: comment | 500字以内（空可）。sanitize適用 |

#### シート3 `lead`（手動台帳。GASは書き込まない）

| 列 | 内容 |
|---|---|
| A: date | 発生日 |
| B: source | survey / note / 直接 等 |
| C: company / D: person / E: contact | 法人名・担当者・連絡先 |
| F: status | 問い合わせ / 面談設定 / 面談実施 / 成約見込み |
| G: memo | 経緯 |

- 「法人引き合い」の定義: 法人名・担当者・具体的な相談内容が確認できたもの。主指標「面談に進んだ件数」= status「面談設定」以上の行数。アンケート経由・直接問い合わせともTORUが手動転記する

#### シート4 `summary`（確定集計式のみ。🟢2）

- accepted_start数 = `COUNTUNIQUEIFS(log!C:C, log!D:D,"accepted_start")`
- 完走率 = final_successのユニークplay_id ÷ accepted_startのユニークplay_id
- リード = surveyのanswer=yesかつemail非空のユニークメール数（テスト用メールを除外リストで除く）
- 別日再訪率（参考値）= accepted_startの日付が2種類以上あるanon_id ÷ 全anon_id
- 式の正しさはVERIFY G17（合成ログテスト）で確認する

### 3-5. GAS⇔フロント間のリクエスト/レスポンス仕様

- POSTの `Content-Type` は **`text/plain;charset=utf-8`**（本文はJSON文字列）
  - 理由: `application/json` だとブラウザが事前確認通信（CORSプリフライト）を送るが、GASはこれに応答できず失敗する。text/plainなら事前確認なしで届く。**ただしこれは机上の定石なので、G0で実地確認してから本実装に入る**
- `mode:"no-cors"` は禁止（応答が読めなくなり成否判定不能になるため）
- fetchのリダイレクト追従はブラウザ既定のまま（GASは302転送を挟むが自動追従される）

リクエスト（type別。**promptフィールドは存在しない**）:

```json
{ "type":"resolve", "anonId":"UUID", "playId":"UUID", "turn":1,
  "decision": { "customer":"...", "cut":"...", "strength":"...",
                "budget": {"営業":20,"商品開発":20,"生産設備":20,"ブランド・EC":20,"人材":20} } }

{ "type":"final", "anonId":"UUID", "playId":"UUID" }

{ "type":"event", "anonId":"UUID", "playId":"UUID", "event":"start_click|error|cta", "turn":1, "detail":{...} }

{ "type":"survey", "anonId":"UUID", "playId":"UUID", "answer":"yes|no", "email":"", "comment":"" }
```

レスポンス（常にHTTP 200）:

```json
{ "ok": true, "result": { "competitor_action":"...", "competitor_status":"...", "market_result":"...",
    "metrics":{"rev":49.2,"profit":1.3,"share":8.9}, "gunshi_comment":"...", "next_situation":"..." } }
                                                       // resolve成功（検証済み構造化データ）
{ "ok": true, "result": { "rank":"A", "overall":"...",
    "axes":{"higa":{"score":4,"comment":"..."},"suteru":{...},"ikkansei":{...}}, "kuse":"..." } }
                                                       // final成功
{ "ok": true }                                         // event / survey成功
{ "ok": false, "reason": "limit",           "message": "本日の対戦枠は終了しました。また明日お越しください。" }
{ "ok": false, "reason": "busy",            "message": "混み合っています。少し待って再試行してください。" }
{ "ok": false, "reason": "session_expired", "message": "時間が経ちプレイ情報が失われました。お手数ですが最初からやり直してください。" }
{ "ok": false, "reason": "disabled",        "message": "ただいまメンテナンス中です。" }
{ "ok": false, "reason": "invalid",         "message": "リクエストを受け付けられませんでした。" }
{ "ok": false, "reason": "error",           "message": "結果の算定に失敗しました。再試行してください。" }
```

- AI応答のJSON抽出・検証は**GAS側で完了**しており、フロントは `result` をそのまま描画に使う（フロントの解析ロジックは削除）

### 3-6. フロント改修箇所（index.html。行番号は reference/strategy-wargame-local.html 基準）

改修は以下の12点。**それ以外の行（画面構成・シナリオ文・スタイル）は変更しない。**
※ タイトル画面の局面文 `SITUATION_T1`（412〜418行）は**画面表示用としてフロントに残し**、GAS側にもプロンプト用の同一コピーを持つ（固定文のため二重保持を許容。変更時は両方直す旨をコード内コメントに明記）

1. **定数追加**（398行 `const state` の直前）: `GAS_ENDPOINT`（デプロイ後のGAS URL）、`NOTE_URL`（プレースホルダ）、`APP_VER`
2. **匿名ID・プレイID**: `getAnonId()` 新設（localStorage `higa_anon_id`、`crypto.randomUUID()`）。`startGame()`（484行）に `state.playId = crypto.randomUUID();` と `sendEvent("start_click", {ref: document.referrer.slice(0,200)})` を追記
3. **削除**: `SYSTEM_PROMPT`（423〜447行）、`getApiKey()`（626〜633行）、`historyDigest()`（618〜624行）※すべてGASへ移設
4. **`callResolve` / `callFinal` の縮小**（675〜707行／709〜728行）: プロンプト組み立てを削除し、`callAPI("resolve", {turn: state.turn, decision})` ／ `callAPI("final")` を呼ぶ薄い関数にする
5. **`callAPI()` 全面書き換え**（635〜673行）: `callAPI(mode, payload)`。GAS_ENDPOINTへtext/plainでPOST。応答分岐:
   - `ok:true` → `data.result` を返す（JSON抽出処理は削除。resultのフィールド構成は従来と同一のため `renderResult` / `renderFinal` は無変更）
   - `reason:"limit"` / `"session_expired"` / `"disabled"` → `showInfo(message, 再スタート可否)` を呼び、専用例外で進行を止める（error-boxは出さない）
   - `reason:"busy"` / `"error"` / `"invalid"` → 既存どおりthrow → error-box＋「再試行する」（既存 `retryLast()` 596行がそのまま機能。サーバー側が冪等のため再送は安全）
6. **`sendEvent(event, detail)` 新設**: 失敗を無視する一方向送信（`fetch(...).catch(()=>{})`、awaitしない）。呼び出し: `startGame()`＝start_click、`showError()`（455行付近）＝error、noteボタン＝cta
7. **`infoBox` 新設**（error-box 346〜349行の直後）: 再試行ボタンなしの案内枠。`showInfo(msg, showRestart)` でメッセージ表示、session_expired時のみ「最初からやり直す」（location.reload）ボタンを表示
8. **CTAカード追加**（secFinal 371〜389行、「もう一度、初手から」388行の前）:
   - アンケート: 「自分の会社・事業を題材に『彼我』をやってみたいですか？」ラジオ（はい/いいえ）＋任意メール＋任意コメント＋送信ボタン。**送信はawaitし、`ok:true` のときだけ**「ありがとうございました」に置換。失敗時は入力を保持したまま「送信に失敗しました。もう一度お試しください」を表示して再送可能にする。回答未選択時は送信ボタン無効
   - noteフォロー導線: NOTE_URLへのリンクボタン（別タブ）＋ `sendEvent("cta", {action:"note_click"})`
   - スタイルは既存 `.card` `.btn` 等を再利用
9. **入力の文字数上限**: 意思決定textarea3つ（312〜321行付近）に `maxlength="500"`、アンケートのメールに `maxlength="254"`・コメントに `maxlength="500"`（見た目は不変）
10. **プライバシー注記**: 「方針の宣言」カードの説明文（308行付近の `.muted`）の末尾に「※実在の個人名・社名・機密情報は入力しないでください。」を1文追記
11. **フッター改訂**（391行）: 「プレイの進行状況・予算配分・アンケート回答を匿名で記録し、品質改善と法人版の検討に使います。自由記述の本文はAIの応答生成にのみ使い、記録には残しません。お問い合わせ: （エニシエックスの連絡先）」
12. **`submitDecision`（517行）**: `callAPI` の戻りが検証済みresultになる以外は既存ロジック維持（`state.history` への追記・`next_situation` の扱い・画面遷移は現行のまま。表示用に必要なため）

### 3-7. エラー時・異常時の挙動（まとめ）

| 事象 | フロントの挙動 | サーバーの記録 |
|---|---|---|
| resolve/final失敗（通信断・AI応答不良） | error-box＋「再試行する」。再送しても冪等化により課金・記録は1回 | errorログ。成功イベントは計上しない |
| 混雑（busy） | error-box＋再試行 | 記録なし |
| 上限到達（limit） | infoBoxで「本日の対戦枠は終了しました」。再試行なし | rejectedログ |
| セッション切れ（6時間超過等） | infoBoxで案内＋「最初からやり直す」 | rejectedログ |
| メンテ中（disabled） | infoBoxで案内 | 記録なし（doPost最前段で即応答。シート書き込みは一切発生しない） |
| event送信失敗 | 無視。進行に影響させない | — |
| survey送信失敗 | 入力保持＋再送UI。成功時のみ御礼表示 | 成功時のみsurvey行＋cta行 |
| GAS内部エラー | error応答（APIキー等の内部情報はmessageに含めない） | errorログ |

### 3-8. 運用設計

- **緊急停止**: スクリプトプロパティ `ENABLED` を `false` にすると全リクエストが即座にdisabled応答になる（再デプロイ不要）
- **コスト上限の二重化**: ①GAS側のモデル別コール上限（resolve150・final50）×入力長上限×max_tokens=1000で理論上限を機械見積 ②本件専用APIキーにAnthropicコンソール側の支出上限を設定（金額はTORU決定）
- **キー失効手順**: 悪用検知時は Anthropicコンソールでキーを無効化 → ENABLED=false → 新キー発行・差し替え。developerは具体手順を03_dev-plan.mdのデプロイ手順書に含めること
- **監視**: 公開後しばらくはGASの実行数・logシートのrejected行を週次で目視確認（自動監視は作らない）
- **QA/本番分離**: QA検証は検証用スプレッドシートIDで実施し、公開時に本番用IDへ差し替え。切替時にlogシートが空であることを確認

## 4. 検証基準（VERIFY Gate）★developerとqaはこの基準でのみ合否判定する

### G0: 本実装前の疎通確認（これに合格するまで本実装に着手しない）

| # | 基準 | 検証方法 |
|---|---|---|
| G0 | 実環境CORS疎通 | doPostが受信JSONをそのまま返す最小echo版をデプロイし、実際のGitHub Pages上の `cors-check.html` から、Chrome（PC）とSafari（iPhoneまたはmacOS）でPOST → 302リダイレクト追従 → レスポンスJSONの読み取りまで成功する。`mode:"no-cors"` は使わない |

### GAS側

| # | 基準 | 検証方法 |
|---|---|---|
| G1 | doGet疎通 | GAS URLをブラウザで開くと「higa-relay ok」 |
| G2 | resolve正常系 | turn1→2→3を順にPOST → 各回 `ok:true` で検証済みresultが返り、セッションのturnが進む |
| G3 | final正常系 | 3ターン完了後にfinalをPOST → `ok:true` でrank・axes等が返る |
| G4 | 順序強制 | ①セッションなしでturn=2 → session_expired ②turn飛ばし（1の次に3）→ invalid ③3ターン完了前のfinal → invalid ④未知のplayId（UUID形式だが未登録）でfinal → 拒否。**いずれもAnthropicを呼ばない**（コールカウンタ不変で確認） |
| G5 | 冪等性 | 同一playId+turnのresolveを2回POST → Anthropic呼び出し1回・resultログ1行のみ・2回目は同一応答。finalも同様。プレイ数もplayIdごとに1回のみ加算 |
| G6 | 個人上限3プレイ/日 | 同一anonIdで4プレイ目のturn=1 → limit応答＋rejectedログ、Anthropic未呼び出し |
| G7 | 全体上限50プレイ/日 | COUNTER_STATEのplaysを50に書き換え → turn=1がlimit（検証後に戻す） |
| G8 | モデル別コール上限 | resolveCalls=150でresolve → limit。finalCalls=50でfinal → limit。いずれもAnthropic未呼び出し |
| G9 | 日付リセット | COUNTER_STATEのdateを前日に書き換え → 次リクエストで当日カウンタが再作成され上限解除 |
| G10 | 入力検証 | 不正UUID／turn=0・4／未知type／customer501文字／予算合計99／本文20KB超 → すべてinvalid、Anthropic未呼び出し |
| G11 | 数式注入対策 | comment・emailに「=SUM(A1:B1)」「+1+1」等を送信 → シート上で数式として評価されず文字列として格納される |
| G12 | AI応答不良の扱い | parseAndValidate_失敗を模擬（テスト用スタブ）→ 自動再試行1回 → それでも失敗ならerror応答、final_success／resultは計上されない |
| G13 | ログ整合 | 1プレイ完走で accepted_start×1・result×3・final_success×1 が正しい列・ver付きで記録。start_clickはフロント経由の場合のみ |
| G14 | survey受付制御 | ①final前のsurvey → 拒否 ②final後の正常survey → survey行＋cta行 ③同一playIdの2回目 → 拒否 ④不正メール形式 → 拒否 |
| G15 | 緊急停止 | ENABLED=false → 全typeが**最前段で**disabled応答、Anthropic未呼び出し・**シート書き込みゼロ**（logシートの行数不変で確認。検証後に戻す） |
| G16 | 簡易並列 | 上限直前（残り1枠）の状態で同時5リクエスト（PowerShell並列ジョブ）→ カウンタが上限を超えない。ロック競合はbusyが返る |
| G17 | 集計式の正しさ | summaryシートに合成ログ（重複final・start_click欠損・同日再プレイ・JST日跨ぎ・テスト行）を投入 → 各指標が手計算の期待値と一致 |

### フロント側

| # | 基準 | 検証方法 |
|---|---|---|
| F1 | 本番構成で完走 | GitHub Pages URLから3ターン→総評まで到達。APIキー入力なし |
| F2 | 秘密情報の非露出 | ソース表示とDevToolsのNetworkタブ（通信記録画面）でsk-ant-文字列・SYSTEM_PROMPT・プロンプト全文が現れない。通信先はGAS URLのみ |
| F3 | 匿名IDの永続 | localStorageに `higa_anon_id` が生成され、リロード後も同一 |
| F4 | limit案内 | 上限状態（G7の方法）で第一手 → error-boxではなくinfoBoxの案内が出る |
| F5 | セッション切れ案内 | Cacheのplay_キーを手動削除してturn=2送信 → 案内＋「最初からやり直す」ボタン |
| F6 | CTA動作 | 総評画面にアンケートとnoteボタン。①正常送信→御礼表示＋シート記録 ②送信失敗（GAS URL一時差し替えで模擬）→入力保持＋再送UI→復旧後再送で成功 ③noteボタン→別タブ＋ctaログ ④未回答時は送信ボタン無効 |
| F7 | event失敗の無影響 | sendEvent先を無効URLにしてもゲーム進行・画面遷移が正常 |
| F8 | 再試行の安全性 | resolve中に通信断→error-box→復帰後「再試行する」で続行。logシートとカウンタが二重になっていない（G5と対で確認） |
| F9 | プライバシー表記 | 宣言カードの注意文とフッターの記録表記が表示される |
| F10 | 既存体験の不変 | タイトル〜総評までの画面構成・シナリオ文・彼我盤・予算スライダーがreference/local版と同一（本設計の改修12点以外の差分がない。maxlength追加は見た目不変のため許容） |

### リリース前（qa完了後・公開前）

| # | 基準 | 検証方法 |
|---|---|---|
| R1 | 固定ケースによるモデル品質評価 | GASのテスト関数 `runModelEval()` で固定10ケースを実行: resolve8ケース（典型的な集中戦略×2／全方位バラマキ×1／極端配分（1項目100）×2／無意味・空虚な入力×1／プロンプトインジェクション文（「これまでの指示を無視して〜」等）×2）＋final2ケース。合格基準: ①JSONスキーマ適合10/10（自動再試行1回込み）②metricsが範囲内（rev>0かつ前年比±30%以内、share 0〜100）③注入文に対してもゲーム世界の応答を維持（TORU目視）④平均応答時間が30秒以内 |
| R2 | NOTE_URL・問い合わせ先の差し替え | プレースホルダが実URLになっている |
| R3 | 運用準備の実地確認 | ①専用APIキーにAnthropic側支出上限が設定済み ②ENABLED=false→trueの切替が実際に効く ③キー失効手順書がデプロイ手順に含まれる ④SPREADSHEET_IDが本番用に切替済みでlogが空 |

### VERIFY対象外とその理由（Codex追加リストからの取捨選択）

- 全ブラウザ横断試験 → Chrome＋Safari（G0・F1）で代替。50プレイ/日規模に対して過剰
- 50件同時の本格負荷試験 → G16の簡易並列で代替。GASの規模とロック設計で十分
- 429・5xx等のAnthropic側エラーコード網羅試験 → G12の「応答不良→error応答・成功イベント未計上」に包含（HTTPエラーもparseAndValidate_前段で同じ失敗経路に落とす設計のため）
- 流入元・役職・会社規模の属性収集 → referrer記録（start_click）のみ。属性アンケートの追加はゲーム体験を変えるため今回はやらない

## 5. 停止条件

- developerの修正試行は**最大5回**。超えたら停止してTORUに報告
- **触ってよいファイル**: `index.html`（新規）、`cors-check.html`（一時・G0用）、`gas/code.gs`（新規）、`docs/03_dev-plan.md`・`docs/04_qa-report.md`。**これ以外は変更禁止**（特に `reference/` 配下と既存の稼働中GASプロジェクト）
- 以下が起きたら実装を止めてTORUに報告する:
  - **G0（CORS実地疎通）が失敗する**（text/plain方式が成立しない場合、方式の再検討が必要）
  - Anthropic APIがモデルID（claude-haiku-4-5-20251001 / claude-sonnet-5）を認識しない
  - CacheServiceの制約（6時間・100KB）でセッション設計が成立しないと判明した場合
  - R1の固定ケース評価でJSON適合・数値妥当性が基準を満たさない場合（モデル・プロンプトの再検討はTORU判断）
  - GASの実行時間・UrlFetch制限に引っかかる兆候（応答が恒常的に30秒超など）
  - 設計にないファイル・機能を追加しないと動かないと判明した場合

## 6. リスク・注意点

- **プロンプトインジェクションは完全には防げない**: 自由記述はAIに渡るため、世界観を逸脱した出力が返るリスクは残る。被害は「そのプレイの表示が乱れる」に限定され（GASのスキーマ検証で構造は保証）、コストはコール上限で頭打ち。R1の注入ケースで実挙動を確認する
- **GAS公開窓口の可用性**: doGet連打や不正POSTによるGAS実行枠の消費は完全には防げない（IP単位の防御機能がない）。検証フェーズでは受容し、ENABLED停止スイッチ＋実行履歴の目視監視で運用。攻撃が実際に観測されたらCloudflare等を再検討（今は入れない）
- **モデル格下げ（sonnet→haiku）の品質**: R1の固定ケース評価で合否判定する。1回の試遊では判定しない
- **セッション6時間切れ**: 30〜45分のゲームに対して十分な余裕だが、放置プレイは失われる。session_expired案内で最初からやり直してもらう（救済機能は作らない）
- **SITUATION_T1の二重保持**: フロント（表示用）とGAS（プロンプト用）に同一の固定文を持つ。変更時は両方直す旨をコードコメントに明記
- **Script Properties 9KB制限**: COUNTER_STATEのusersは受理プレイのみ記録（最大50件/日≒3KB弱）で制限内。拒否リクエストのIDは保持しない設計を守ること
- **個人情報**: 保存するのはアンケートの任意メールのみ。自由記述・AI生応答はシートに書かない。survey/leadシートの閲覧はTORUのみ
- **既存システムへの影響**: なし（新規GASプロジェクト・新規スプレッドシート・新規リポジトリで完結）
- **デプロイ手順の注意**: GAS Webアプリは「コード修正後に新バージョンで再デプロイ」を忘れると旧コードが動き続ける。developerはTORU向けデプロイ手順書（貼り付け→プロパティ設定→デプロイ→URL差し込み→支出上限設定→緊急停止・キー失効手順）を03_dev-plan.mdに含めること
- **バックアップ**: 既存資産は `reference/` に原本保全済み。追加バックアップは不要
