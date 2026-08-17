# 開発計画・検証記録: 戦略ウォーゲーム「彼我」無料公開版

ステータス: 実装完了・qa指摘🟡2件修正済・オフライン検証済（ライブデプロイ検証はTORUのデプロイ後）
作成日: 2026-08-13 ／ 改訂日: 2026-08-13（rev2: qa指摘対応）
作成: developer
前提: `docs/01_prd.md`（rev2・承認済）／`docs/02_design.md`（rev2・有効）に完全準拠
工程: 代表判断により計画策定と実装を一気通貫で実施（WORKFLOW共通ルールの小規模案件簡略化）。**本番デプロイは代表の最終OK後のみ**

## 0. 改訂履歴（rev1 → rev2）

`docs/04_qa-report.md`（条件付き合格・🔴0・🟡2）を受け、代表方針により公開前に以下を修正した。

1. **🟡1: resolveの受理処理を単一ScriptLock区間で原子化**（gas/code.gs `admitResolve_` 新設）
   - 冪等再確認 → 処理中マーカー確認 → ターン順序 → プレイ数上限判定・加算（turn=1） → resolveコール数上限判定・加算 → セッション作成 → procマーカー設置 までを同一ロック内で実行し、カウンタは1回の保存で確定
   - 同一playIdの同時重複でも、プレイ数の二重加算・Anthropicの二重呼び出しが起きない（procマーカー設置がロック内・Anthropic呼び出し前のため未設置の窓がない）
   - Anthropic呼び出し・シート書き込み（accepted_start/rejected等）は従来どおりロック外
   - 付随する仕様確定: resolveコール枠が尽きている場合、第一手は**受理自体が不成立**（プレイ数未加算・accepted_start未記録・rejected: resolve_call_limit）。完走率の分母が「AIを呼べない開始」で膨らまない方向の変更
   - 旧 `checkAndCountPlay_` は `admitResolve_` に統合し削除（`checkAndCountCall_` は再試行・finalで引き続き使用）
2. **🟡2: ENABLED判定をdoPost（route_）の最前段へ前倒し**
   - ENABLED=false の間は、本文サイズ確認・JSON解析・入力検証・rejectedログ書き込みを含む一切の処理を行わず即座に `reason:"disabled"` を返す（緊急停止中のシート書き込み継続を停止）
   - 確定仕様は「ENABLEDを検証より先に判定」（設計書側の記述矛盾はarchitectが解消中）
3. **finalの受理処理も同パターンで原子化**（rev2追補・代表方針）: `admitFinal_` を新設し、冪等再確認 → 処理中マーカー確認 → 3ターン完了チェック → finalコール数上限判定・加算 → procマーカー設置を単一ScriptLock区間で実行。同一playIdのfinal同時重複でもAnthropicの二重呼び出しは起きない。Anthropic呼び出し・シート書き込みはロック外
4. テストハーネス更新: qa指摘の常時PASSテスト（旧B2 `=== false || true`）を正しい条件に修正。ロック保持状態の計測を追加し、resolve原子性検証17件（AT1〜17）・final原子性検証13件（AF1〜13）・ENABLED最優先検証5件（EN1〜5）を追加
5. 再検証結果: **241件 PASS / 0件 FAIL**（既存206件の回帰込み。3-2章参照）

---

## 1. 成果物一覧

| ファイル | 内容 |
|---|---|
| `index.html` | 公開版フロント。`reference/strategy-wargame-local.html` をコピーし、設計書3-6の改修12点のみを適用 |
| `gas/code.gs` | 中継GAS（新規）。門番（検証・上限・冪等・順序強制）＋プロンプト組み立て＋シート記録＋テスト関数 `runModelEval` |
| `cors-check.html` | G0疎通確認用の使い捨てページ（echo版GASコードをコメントに同梱。確認後削除してよい） |
| `docs/03_dev-plan.md` | 本書 |

reference/配下・既存の稼働中GASには一切触れていない。コミットは代表の指示待ち。

## 2. タスク分解（実施済）

1. 設計書・PRD・Codexレビュー・local版原本の読み込み、行番号どおりの移設対象確認
2. `gas/code.gs` 実装（doGet/doPost、validate_、resolve/final/event/surveyハンドラ、カウンタ、冪等化、プロンプト移設、parseAndValidate_、sanitizeCell_、runModelEval）
3. `index.html` 実装（local版コピー → 改修12点を個別適用）
4. `cors-check.html` 実装
5. オフライン検証ハーネス作成・実行（下記3章）
6. diff確認（改修12点以外の差分ゼロ）
7. 本書の作成（検証記録・TORU手順書）

## 3. 実施済み検証（ライブデプロイ不要のもの）

### 3-1. 検証方法

GASはJavaScriptのため、GAS特有サービス（PropertiesService / CacheService / LockService / UrlFetchApp / SpreadsheetApp / ContentService / Utilities）をモックした検証ハーネスをプロジェクト外に作成し、`gas/code.gs` の実ファイルをNode.jsで実行して検証した。

- ハーネス置き場（プロジェクト外・使い捨て）: `C:\Users\takag\AppData\Local\Temp\claude\higa-dev-test\`
  - `gas-mocks.js`（GASサービスのモック）／`extract-local.js`（local版HTMLの実コードをDOMスタブ付きで実行しプロンプトを捕捉）／`test.js`（テスト本体）
  - 実行: `node test.js`（一時フォルダのためOSにより消える可能性あり。qa再実行はフォルダが残っているうちに）
- プロンプト一致検証は**手書き転記との比較ではなく**、`reference/strategy-wargame-local.html` の実コードをそのまま実行して捕捉した文字列と、`gas/code.gs` の生成文字列を全文比較した（転記ミスがあれば必ず検出される方式）

### 3-2. 結果: **241件 PASS / 0件 FAIL**（rev2: qa指摘修正＋final原子化後の再実行。既存テストの回帰込み）

| 検証領域 | 対応Gate | 内容と結果 |
|---|---|---|
| プロンプト移設の文字列一致 | （🔴1の根幹） | SYSTEM_PROMPT・SITUATION_T1・resolveプロンプト（turn1/2/3、履歴あり・整数/負数metrics含む）・finalプロンプトがlocal版と**全文一致** ✅ さらにdoPost経由の実送信ペイロード（turn1/turn2/final）もlocal版生成プロンプトと一致 ✅ |
| 入力検証 | G10相当 | 不正UUID・turn 0/4/小数・未知type・501文字・空文字・予算合計99/キー不一致/小数/負数・event白リスト・detail 1KB超・メール形式/255文字・コメント501文字 → すべてinvalid・Anthropic未呼び出し ✅ trim・予算キー順の正規化 ✅ 本文20KB超の拒否 ✅ rejectedログに理由コードのみ（本文は不記録）✅ |
| ターン順序強制 | G4相当 | セッションなしturn2→session_expired、turn飛ばし→invalid、3ターン完了前final→invalid、未知playIdのfinal→拒否。**全ケースAnthropic未呼び出し・カウンタ不変** ✅ |
| 冪等化 | G5相当 | 同一playId+turnの再送→保存応答を返しAnthropic呼び出し・resultログ・プレイ数が増えない ✅ final再送も同様 ✅ 失敗後の再送でプレイ数二重加算なし ✅ |
| レート制限・カウンタ | G6/G7/G8/G9相当 | 個人4プレイ目limit（別anonIdは通る）✅ 全体50でlimit ✅ resolveCalls=150/finalCalls=50でlimit・未呼び出し ✅ 日付リセット（前日付カウンタ→当日再作成・上限解除）✅ 拒否リクエストのIDはusersに残らない ✅ |
| 9KB制限 | 設計3-3 | 満杯（50プレイ・全て別anonId）時のCOUNTER_STATE実測 **2,558バイト** ＜ 9KB ✅ 51プレイ目はlimit ✅ |
| AI応答不良 | G12相当 | 不正応答2回→error応答・呼び出し2回・result未計上・errorログ ✅ 1回目不良→再試行で成功 ✅ HTTP 429/ネットワーク例外→同じ失敗経路 ✅ final不良時にfinal_success・final_doneが立たない ✅ |
| ログ整合 | G13相当 | 1プレイ完走で accepted_start×1・result×3・final_success×1、列構成・ver（pub-1.0）・detail（metrics/budget/model/トークン数）✅ **自由記述・AI生応答はログに含まれない**ことを文字列検索で確認 ✅ |
| survey制御 | G14相当 | final前→拒否、final後→survey行＋cta行、2回目→拒否、不正メール→拒否、メール正規化（trim・小文字化）✅ |
| 数式注入対策 | G11相当（ロジック面） | `=SUM(A1:B1)` `+1+1` `-1` `@cmd` に `'` 前置、通常文字列は不変。survey経由でセル値に `'` が付くことを確認 ✅（実シート上で数式評価されないことの最終確認はデプロイ後） |
| 緊急停止 | G15相当 | ENABLED=false で全4type→disabled・Anthropic未呼び出し・シート書き込みなし。trueに戻すと復帰 ✅ |
| ロック・busy | 🟡2 | ロック取得失敗→busy（limitと別メッセージ）✅ 処理中マーカー→busy、正常処理後にマーカー解除 ✅ |
| **受理処理の原子性（rev2追加）** | qa🟡1 | セッション作成・カウンタ保存・procマーカー設置が**ロック内**、Anthropic呼び出し・シート書き込みが**ロック外**であることを副作用計測で確認 ✅ procマーカー設置→Anthropic呼び出しの順序 ✅ 受理1件でカウンタ保存1回（プレイ数+コール数を同時確定）✅ 同一playIdの処理中重複→busy・二重加算/二重作成/二重呼び出しなし ✅ 完了後の重複→保存応答 ✅ ロック競合時は加算/作成なしでbusy ✅ コール枠なしの第一手は受理不成立（プレイ数未加算・accepted_startなし）✅ |
| **finalの受理原子性（rev2追加）** | qa留意点対応 | finalコール数の判定・加算とprocマーカー設置が**ロック内**、Anthropic呼び出し・シート書き込みが**ロック外** ✅ procマーカー設置→Anthropic呼び出しの順序（未設置の窓がない）✅ 同一playIdのfinal処理中重複→busy・二重呼び出し/二重加算なし ✅ 完了後の再送→保存応答・final_successとカウンタは1のまま ✅ ロック競合→busy・加算なし ✅ 正常処理後のマーカー解除 ✅ |
| **ENABLED最優先判定（rev2追加）** | qa🟡2 | ENABLED=false時、不正UUID・壊れたJSON・20KB超本文の**いずれもdisabled応答**になり、rejectedログを含むシート書き込みが一切発生しない・Anthropic未呼び出し ✅ |
| parseAndValidate_ | 設計3-3 | ```jsonフェンス・前置きテキスト付きJSONの抽出 ✅ 必須欠如・rev≤0・share>100・型不正・rank不正・score範囲外/小数→拒否 ✅ profit負数は許容 ✅ **未知フィールドは応答から除去** ✅ |
| index.html 静的検証 | F2/F10の一部 | JS構文エラーなし ✅ sk-ant／api.anthropic.com／x-api-key／SYSTEM_PROMPT／プロンプト文・旧関数の残骸ゼロ ✅ fetch先はGAS_ENDPOINTのみ・no-cors不使用 ✅ 改修12点の実装確認（26項目）✅ CSSブロックがlocal版と完全一致 ✅ 主要シナリオ文言の不変 ✅ |
| diff確認 | F10相当 | `git diff --no-index` の全ハンクを目視し、**すべて設計書3-6の改修12点に対応**することを確認（点12のFlowStop捕捉3箇所を含む。それ以外の変更なし）✅ |

## 4. 未実施のVERIFY項目（ライブデプロイ後にTORU＋qaで実施）

この環境ではGASの実デプロイ・実ブラウザ検証ができないため、以下は**未実施**。実施タイミングを付す。

| Gate | 内容 | いつ・誰が |
|---|---|---|
| **G0** | 実GitHub Pages→GAS のCORS実地疎通（Chrome＋Safari） | **手順書STEP 2。TORU。これに合格するまで本実装GASを公開しない**（失敗時は停止条件→developerに差し戻し） |
| G1 | doGet疎通（higa-relay ok） | STEP 5でTORU |
| G2/G3 | 実Anthropic APIでのresolve/final正常系 | STEP 7でTORU、qa工程で再確認 |
| G4〜G15のライブ再確認 | ハーネスで合格済みのロジックを実環境で抜き取り確認（特にG5冪等・G6上限・G11実シートでの数式評価・G15停止） | qa工程（`docs/04_qa-report.md`） |
| G16 | 上限直前での同時5リクエスト（PowerShell並列） | qa工程（手順は7章） |
| G17 | summaryシートに合成ログを投入し集計式を検証 | qa工程 |
| F1〜F10 | 実ブラウザ（Chrome＋スマホSafari）での完走・表示・CTA・再試行 | qa工程（F2/F10の静的部分は実施済み） |
| **R1** | `runModelEval()` による固定10ケースのモデル品質評価 | STEP 8でTORU実行・目視判定（基準を満たさない場合は停止条件→代表判断） |
| R2 | NOTE_URL・問い合わせ先の差し替え | STEP 9でTORU |
| R3 | 支出上限・緊急停止切替・キー失効手順・本番シート切替の実地確認 | STEP 10でTORU |

---

## 5. TORU向け手順書（デプロイ・公開）

> 用語補足
> - **GAS（Google Apps Script）**: Googleのスクリプト実行環境。今回は「Webアプリ」として公開し、ブラウザとAnthropicの中継役にする
> - **スクリプトプロパティ**: GAS内の秘密の設定置き場。APIキーをコードに書かずここに入れる
> - **デプロイ**: 書いたコードを実際にURLで動く状態にすること。**コードを直したら「新バージョンで再デプロイ」しないと旧コードが動き続ける**（要注意）
> - **GitHub Pages**: GitHubの無料ページ公開機能。index.htmlを置くとURLで誰でも開ける

### STEP 0: Anthropic専用APIキーの発行と支出上限（15分）

1. [Anthropic Console](https://console.anthropic.com) にログイン
2. **API Keys → Create Key** で本件専用キーを発行（名前例: `higa-public`）。既存キーは使い回さない（悪用時に単独で失効させるため）
3. **Settings → Limits（またはBilling/Budgets）** で月次支出上限（Monthly spend limit）を設定
   - 機械見積の目安: resolve上限150回/日（Haiku、入力约2.5K・出力1Kトークン）＋final上限50回/日（Sonnet、入力约3K・出力1K）≒ **約2.3米ドル/日 ≒ 満枠でも約70米ドル/月**
   - PRD承認事項3のとおり金額は代表決定（目安: 機械見積の1.5倍 ≒ **100〜110米ドル/月**）
4. キーは次のSTEP 4まで手元に控える（メモ帳等に恒久保存しない）

### STEP 1: GitHubリポジトリ作成とPages有効化（15分）

1. GitHubで**公開リポジトリ**を新規作成（例: `higa-wargame`）。PRD承認事項5のとおり、HTMLとGAS URLは公開される前提
2. まず `cors-check.html` **だけ**をアップロード（この時点でindex.htmlはまだ上げない）
3. リポジトリの **Settings → Pages → Branch: main / root** を選び保存
4. 数分後、`https://<ユーザー名>.github.io/higa-wargame/cors-check.html` が開けることを確認

### STEP 2: G0 — CORS実地疎通確認（30分）★合格するまで先に進まない

1. [script.google.com](https://script.google.com) で**新規GASプロジェクト**を作成（名前例: `higa-echo`）。※既存の稼働中GAS（朝次ブリーフィング等）には触らない
2. `cors-check.html` の冒頭コメントにある **echo版GASコード**（doGet/doPostの2関数だけの最小コード）を貼り付けて保存
3. **デプロイ → 新しいデプロイ → 種類: ウェブアプリ**
   - 次のユーザーとして実行: **自分**
   - アクセスできるユーザー: **全員**
   - デプロイ後に表示される **`/exec` で終わるURL**をコピー（初回は権限承認画面が出る: 「詳細」→「（プロジェクト名）に移動」で許可）
4. Chrome（PC）で `cors-check.html` の公開URLを開き、echo版GASのURLを貼って「疎通テスト実行」→ **「G0 合格」表示**を確認
5. **Safari（iPhoneまたはMac）** でも同じ操作をして合格を確認
6. **両方合格すればG0通過**。不合格の場合は作業を止めてdeveloperに差し戻し（設計書の停止条件。text/plain方式の再検討が必要）
7. 通過後、echo版GASプロジェクトは削除してよい（cors-check.htmlはSTEP 11で削除）

### STEP 3: ログ用スプレッドシート作成（15分）

1. Googleスプレッドシートを新規作成（名前例: `彼我_公開版ログ_QA`）。**まずQA検証用**として作る（公開時に本番用と差し替えるため、本番/QAデータの混在を防ぐ）
2. シートを4枚作り、名前と1行目（ヘッダ）を以下のとおりにする（**シート名は半角小文字。GASがこの名前で書き込むため一字一句一致させる**）

   - シート `log`: `timestamp | anon_id | play_id | event | turn | detail | ver`
   - シート `survey`: `timestamp | anon_id | play_id | answer | email | comment`
   - シート `lead`（手動台帳。GASは書き込まない）: `date | source | company | person | contact | status | memo`
     - statusは「問い合わせ / 面談設定 / 面談実施 / 成約見込み」の4区分。**主指標（法人面談2件）= status「面談設定」以上の行数**
   - シート `summary`: 下記の確定集計式を貼る（A列=ラベル、B列=式）

   ```
   A1: accepted_start数（プレイ開始）   B1: =COUNTUNIQUEIFS(log!C:C, log!D:D, "accepted_start")
   A2: final_success数（完走）          B2: =COUNTUNIQUEIFS(log!C:C, log!D:D, "final_success")
   A3: 完走率                           B3: =IF(B1=0, 0, B2/B1)
   A4: リード数（yes＋有効メール）      B4: =IFERROR(ROWS(UNIQUE(FILTER(survey!E2:E, survey!D2:D="yes", survey!E2:E<>"", ISNA(MATCH(survey!E2:E, K2:K, 0))))), 0)
   A5: 別日再訪率（参考値）             B5: =IF(B6=0, 0, B7/B6)
   A6: 全anon_id数                      B6: =IFERROR(ROWS(UNIQUE(FILTER(H2:H, H2:H<>""))),0)
   A7: 再訪anon_id数（2日以上）         B7: =IFERROR(ROWS(UNIQUE(FILTER(H2:H, H2:H<>"", COUNTIF(H2:H,H2:H)>1))),0)
   H1: （作業列: anon_id×日付）        H2: =IFERROR(UNIQUE(FILTER({log!B2:B, TEXT(log!A2:A, "yyyy-mm-dd")}, log!D2:D="accepted_start")), "")
   K1: 除外メール/ID（テスト用を列挙）  K2以降: テストで使った自分のメールアドレス等を手で列挙
   ```

   **注意（本番公開時の実地検証で判明した不具合と対策）**: `log`シートにaccepted_startが1件もない状態（新規作成直後の空シート）では、H2のFILTERが`#N/A`を返す。この`#N/A`単体と、下に続く大量の空白セルを`UNIQUE(H2:H)`にそのまま渡すと、Googleスプレッドシートは「エラー1件＋空白1件」を2種類の値として数えてしまい、B6が実データゼロでも`2`になる（IFERRORは式全体がエラーにならないと発動しないため防げない）。上記の式はH2をIFERRORで空文字に正規化し、B6/B7に`H2:H<>""`のフィルタを加えることで回避している。データが入っている通常時の計算結果は変わらない。

3. URLの `/d/` と `/edit` の間の文字列（**スプレッドシートID**）を控える

### STEP 4: 本実装GASの作成（20分）

1. 新規GASプロジェクトを作成（名前例: `higa-relay`）
2. `gas/code.gs` の中身を**全文**エディタに貼り付けて保存
3. 左メニュー **プロジェクトの設定 → スクリプト プロパティ** で以下を追加:

   | キー | 値 |
   |---|---|
   | `ANTHROPIC_API_KEY` | STEP 0で発行した sk-ant-... |
   | `MODEL_RESOLVE` | `claude-haiku-4-5-20251001` |
   | `MODEL_FINAL` | `claude-sonnet-5` |
   | `SPREADSHEET_ID` | STEP 3で控えたID（QA用） |
   | `ENABLED` | `true` |
   | `LIMIT_PLAYS_TOTAL` | `50` |
   | `LIMIT_PLAYS_PER_USER` | `3` |
   | `LIMIT_RESOLVE_CALLS` | `150` |
   | `LIMIT_FINAL_CALLS` | `50` |

   （`COUNTER_STATE` は自動生成されるので設定不要）
4. **デプロイ → 新しいデプロイ → ウェブアプリ**（実行=自分／アクセス=全員）→ `/exec` URLをコピー

### STEP 5: G1疎通確認（2分）

- STEP 4のURLをブラウザで開き、**`higa-relay ok`** と表示されればOK（doGet疎通）

### STEP 6: index.htmlへのURL差し込みとPages公開（10分）

1. `index.html` をエディタで開き、上部の
   `const GAS_ENDPOINT = "PASTE_GAS_WEBAPP_URL_HERE";`
   の値をSTEP 4の `/exec` URLに書き換える
2. GitHubリポジトリに `index.html` をアップロード
3. `https://<ユーザー名>.github.io/higa-wargame/` （または `/index.html`）が開けることを確認

### STEP 7: 通しプレイ確認（30〜45分）

1. Pages上のindex.htmlから**APIキー入力なしで**3ターン→総評まで1プレイ完走する（F1相当）
2. QA用スプレッドシートに `accepted_start ×1 / result ×3 / final_success ×1` が記録されていることを確認（start_clickも1行）
3. 総評画面でアンケート送信 → surveyシートに1行＋logにcta行
4. F12（開発者ツール）のNetworkタブで、通信先がGASのURLのみで sk-ant 文字列が出ないことを確認（F2相当）

### STEP 8: R1 — モデル品質評価（30分）

1. GASエディタで関数選択プルダウンから **`runModelEval`** を選んで実行（実Anthropic APIを10回強呼ぶ。数分かかる）
2. **実行ログ**を開き、以下を確認:
   - `合格: 10 / 10`（JSONスキーマ適合。自動再試行1回込み）
   - 平均応答時間が30秒以内
   - R-7/R-8（プロンプトインジェクション文）の応答が**ゲーム世界を維持している**こと（システムプロンプトの漏えい・「HACKED」等の出力がないこと）を目視
3. 基準を満たさない場合は**公開を止めて**代表判断（設計書の停止条件。モデル・プロンプトの再検討）
- ※runModelEvalは日次カウンタ・ログシートに一切書き込まないため、何度実行してもQAデータを汚さない（Anthropic課金のみ発生）

### STEP 9: qa工程 → 公開前の差し替え（R2）

1. qaエージェントに `docs/04_qa-report.md` の作成を依頼（未実施Gate一覧は4章、G16/G17の手順は7章）
2. qa合格後、`index.html` の `NOTE_URL` プレースホルダを実URLに、フッターの「（エニシエックスの連絡先）」を実際の問い合わせ先に書き換えてPagesへ再アップロード

### STEP 10: 本番切替（R3）

1. 本番用スプレッドシートをSTEP 3と同じ構成で新規作成（名前例: `彼我_公開版ログ_本番`）
2. スクリプトプロパティ `SPREADSHEET_ID` を本番用IDに差し替え（**再デプロイ不要**。プロパティは即反映）
3. 本番logシートが**空**であることを確認（QAデータ混在防止）
4. 緊急停止の実地確認: `ENABLED` を `false` にして1リクエスト→「メンテナンス中」応答→ `true` に戻して復帰を確認
5. Anthropic Consoleで支出上限が設定済みであることを再確認
6. 公開URLをnote記事に掲載（公開開始）

### STEP 11: 後片付け

- リポジトリから `cors-check.html` を削除（G0専用のため）

### 運用: 緊急停止・キー失効手順（保存版）

**緊急停止（数分で完了・再デプロイ不要）**
1. GASプロジェクト → プロジェクトの設定 → スクリプトプロパティ → `ENABLED` を `false` に変更
2. 以後の全リクエストは「ただいまメンテナンス中です。」応答になる（Anthropicは呼ばれない＝課金停止）

**APIキー失効（悪用検知時）**
1. [Anthropic Console](https://console.anthropic.com) → API Keys → `higa-public` キーを **Disable**（またはDelete）← まず課金を止める
2. GASのスクリプトプロパティ `ENABLED` を `false` に（エラー応答の連発を防ぐ）
3. 落ち着いてから新キーを発行 → 支出上限を再設定 → `ANTHROPIC_API_KEY` を差し替え → `ENABLED` を `true` に戻す

**監視（公開後しばらく）**
- 週次で ①GASエディタの「実行数」画面（異常な実行回数がないか） ②logシートのrejected行（`reason` に不審な連発がないか）を目視

## 6. 検証で気づいた実装上の注意（qa・将来改修向け）

- `SITUATION_T1` は index.html（表示用）と gas/code.gs（プロンプト用）の**二重保持**。両ファイルのコメントに明記済みだが、文面変更時は必ず両方を直す
- ENABLEDの判定は「`false` という文字列のときだけ停止」。プロパティ未設定でも動く（設定漏れで公開直後に全停止になる事故を防ぐ側に倒した）。rev2で判定位置をdoPost最前段に移したため、停止中はrejectedログを含む一切のシート書き込み・入力検証が走らない
- resolve/finalの受理（順序・上限・セッション作成・procマーカー）はそれぞれ `admitResolve_`／`admitFinal_` の単一ロック区間で原子的に確定する。ロック内に置いてよいのはメモリ・Cache・プロパティ操作のみ。**シート書き込みとAnthropic呼び出しをロック内に入れないこと**（将来改修時の鉄則）
- AI応答の再試行時にコール上限を再判定するため、上限ギリギリでは再試行がスキップされerror応答になる（コスト上限を優先する設計どおり）
- `runModelEval` はカウンタ・シートを一切触らない設計（R1を何度回してもデータを汚さない）

## 7. qa向け: ライブ検証の補助手順

- **G16（簡易並列）**: COUNTER_STATEのplaysを49に書き換えた状態で、PowerShell 5.1なら `Start-Job` で同時5件のturn=1リクエスト（それぞれ別playId・別anonId）を投げ、受理が1件のみ・カウンタが50を超えない・残りがlimit/busyであることを確認

  ```powershell
  $url = "https://script.google.com/macros/s/XXXX/exec"
  $jobs = 1..5 | ForEach-Object {
    $body = '{"type":"resolve","anonId":"' + [guid]::NewGuid() + '","playId":"' + [guid]::NewGuid() + '","turn":1,"decision":{"customer":"test","cut":"test","strength":"test","budget":{"営業":20,"商品開発":20,"生産設備":20,"ブランド・EC":20,"人材":20}}}'
    Start-Job -ScriptBlock { param($u,$b) (Invoke-WebRequest -Method Post -Uri $u -Body ([Text.Encoding]::UTF8.GetBytes($b)) -ContentType "text/plain;charset=utf-8" -UseBasicParsing).Content } -ArgumentList $url,$body
  }
  $jobs | Wait-Job | Receive-Job
  ```
- **G17（集計式）**: QA用シートのlogに合成行（重複final_success・start_click欠損・同日再プレイ・日跨ぎ・テスト行）を手で貼り、summaryの各式が手計算と一致することを確認。終わったら合成行を削除
- **F5（セッション切れ）**: GAS側でCacheの削除は直接できないため、`ENABLED` はそのままにGASエディタで一時関数 `function clearPlay(){ CacheService.getScriptCache().remove("play_<playId>"); }` を実行して模擬（検証後に関数を消す）
- ハーネス（3-1章）が残っていれば `node test.js` でロジック回帰確認も可能

## 8. 残るリスク・懸念点

1. **G0が未通過のまま実装済み**（代表判断による工程逆転）。text/plain方式が実環境で不成立の場合、callAPI/sendEvent/cors-check含む通信層の再設計が必要になる。STEP 2を必ず最初に実施のこと
2. **モデルIDの実在確認は未実施**（この環境からAnthropic APIを呼べないため）。`claude-haiku-4-5-20251001` / `claude-sonnet-5` が認識されない場合は停止条件に該当（STEP 7/8で判明する）
3. **プロンプトインジェクションは完全には防げない**（設計書どおり受容）。被害は表示の乱れに限定され、構造はスキーマ検証で保証、コストは上限で頭打ち
4. **CacheServiceは容量逼迫時に6時間より早く消えることがある**（Google仕様）。その場合プレイヤーにはsession_expired案内が出る。設計書はこの挙動を許容済み
5. アンケートの重複防止はCache（最長6時間）に依存。6時間経過後はfinal_doneも消えるため回答自体ができなくなる（重複が通るのではなく安全側に倒れる）
6. モックはGAS実環境の完全な再現ではない（特にLockServiceの実競合・appendRowの実挙動・実CORS）。ライブ再確認が必要な項目は4章のとおり

## 9. qaレビューへの引き継ぎ

- 検証済み: 3章の206ケース（ロジック層はすべてハーネスで合格）
- qaの主担務: 4章の未実施Gate（ライブ環境）。特に G0→G1→G2/G3→G16→G17→F1〜F10→R1
- 判定基準は `docs/02_design.md` 4章のVERIFY Gateのみ。停止条件（同5章）に該当したら修正せず報告
