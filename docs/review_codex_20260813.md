# Codexレビュー（2026-08-13、gpt-5.6-sol / 対象: 01_prd.md・02_design.md・reference実装）

## 総評


この設計のまま実装開始は推奨できません。

GAS＋GitHub Pages、`text/plain`、LockService＋Script Propertiesという技術選択自体はMVPとして成立します。問題は、公開ブラウザから送られる `prompt`・`type`・ID・イベントを信頼している点です。そのため、コスト上限・悪用防止・12月の判定ログが同時に崩れます。

### 🔴致命的（実装前に必ず直す）

| 指摘 | 理由 | 修正案 |
|---|---|---|
| 1. 任意のClaude中継として利用できる | `prompt`をブラウザが自由に指定でき、正規プレイの確認も行いません。[02_design.md:29](/C:/Users/takag/Projects/higa-wargame/docs/02_design.md:29) [02_design.md:152](/C:/Users/takag/Projects/higa-wargame/docs/02_design.md:152) SYSTEM_PROMPTをGASへ移しても、任意質問・プロンプトインジェクション・`final`の直接呼び出しは防げません。Anthropicも、公開入力には入力検証・プロンプト強化・反復悪用者の制限を推奨しています。[Anthropic公式](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks) | クライアントから`prompt`を受け取らない。GASは構造化された意思決定だけを受け、プロンプトをサーバー側で組み立てる。playIdごとに現在ターンをサーバー管理し、3ターン完了前の`final`を拒否する。 |
| 2. 「300コール＝費用上限」になっていない | 攻撃者は`final`を300回呼べるため、想定する「Haiku 150＋Sonnet 50」ではなくSonnet 300回になり得ます。さらに入力長が無制限なので、コール数だけでは費用を確定できません。「1日数百円」という記述には根拠がありません。[02_design.md:75](/C:/Users/takag/Projects/higa-wargame/docs/02_design.md:75) [02_design.md:267](/C:/Users/takag/Projects/higa-wargame/docs/02_design.md:267) | `resolve=150回/日`、`final=50回/日`を別々に制限し、プレイ状態とも連動させる。入力文字数と`max_tokens`を固定し、専用APIキー／専用Workspaceに低い支出上限を設定する。Anthropic側にも支出上限機能があります。[Anthropic公式](https://platform.claude.com/docs/en/api/rate-limits) |
| 3. 開始数・完走率が実態を表さない | `start`はクライアントの非同期・失敗無視イベント、`final`はGASがAI応答を得た時点で記録されます。[02_design.md:122](/C:/Users/takag/Projects/higa-wargame/docs/02_design.md:122) 上限で第一手を拒否された人もstartに入り、start送信失敗時は分母から消えます。一方、AI応答が不正JSONで総評画面を表示できなくてもfinalには入ります。完走率が100%を超えることもあり得ます。 | `start_click`と`accepted_start`を分離し、完走率の分母はGASが第一手を受理した`accepted_start`のユニークplayIdにする。GAS側でAI応答をJSON Schema検証し、正常な総評だけを`final_success`として記録する。 |
| 4. 再試行の冪等性がない | 既存の`retryLast()`は同じresolve/finalを再送します。[strategy-wargame-local.html:596](/C:/Users/takag/Projects/higa-wargame/reference/strategy-wargame-local.html:596) 「APIは成功したがレスポンス受信に失敗」の場合、二重課金、二重ログ、プレイ数の二重消費が発生します。 | `playId＋turn＋action`を冪等キーにする。最初の処理を`processing`として確保し、成功応答を保存。再送には保存済み応答を返し、Anthropicを再度呼ばない。 |
| 5. 最重要のリード情報を意図的に捨てる設計 | アンケートは送信成功・失敗にかかわらず「ありがとうございました」に変わります。[02_design.md:203](/C:/Users/takag/Projects/higa-wargame/docs/02_design.md:203) 5件という小さな判定ラインに対して、1件の欠損でも影響が大きすぎます。公開survey APIへの偽回答も無制限です。 | surveyは応答をawaitし、失敗時は入力を保持して再送可能にする。final済みセッションだけ回答可能にし、1プレイ1回答で冪等化。メールを正規化・形式検証し、同一メールは1リードとして集計する。 |
| 6. 入力検証がなく、ログ・カウンタを破壊できる | `anonId`、`playId`、prompt、comment等に型・長さ上限がありません。巨大IDでカウンタJSONを肥大化でき、Script Propertiesは1値9KB制限です。[Google公式](https://developers.google.com/apps-script/guides/services/quotas) event/survey連打によるシート汚染や、メール・コメント欄を使ったGoogle Sheetsの数式注入も可能です。 | POST本文上限、UUID形式、turn、type、予算キー・合計、各テキスト長をGAS側で検証する。全POST種別に総リクエスト制限を設ける。シートへ書く未信頼文字列は先頭の`= + - @`を無害化する。 |
| 7. 成功指標の一部がログから集計できない | 「法人引き合い2件」の記録先と定義がありません。[01_prd.md:76](/C:/Users/takag/Projects/higa-wargame/docs/01_prd.md:76) また、yes＋emailが行数なのか、ユニークメールなのか、テスト・偽メールを含むのかも未定義です。 | `lead`シートまたは手動台帳を設け、法人引き合いの定義を「法人名・担当者・具体的な相談内容が確認できたもの」等に固定する。集計期間、ユニーク単位、テスト除外、メール重複除外を明文化する。 |
| 8. 「収集する個人情報はメールのみ」と実際のログが矛盾 | decisionの自由記述、AI応答、commentを生データで保存します。[02_design.md:123](/C:/Users/takag/Projects/higa-wargame/docs/02_design.md:123) ユーザーが会社名・個人名・機密情報を入力する可能性があり、「匿名で記録」という表示だけでは実態を表しません。[01_prd.md:86](/C:/Users/takag/Projects/higa-wargame/docs/01_prd.md:86) | KPIに不要なAI生応答は保存しないか、保存期間を限定する。入力前に「個人名・機密情報を入力しない」を表示。収集項目、目的、保存期間、問い合わせ先、削除方法を明記し、surveyシートの閲覧者を限定する。 |

### 🟡要検討

| 指摘 | 理由 | 修正案 |
|---|---|---|
| 1. `text/plain`方式は妥当だが、VERIFYがCORSを証明しない | `text/plain`はプリフライトを避けられますが、それだけでブラウザがレスポンスを読める保証にはなりません。PowerShellはCORSを検証しません。F1もローカル実行を許容しており、本番オリジンとは条件が違います。[02_design.md:224](/C:/Users/takag/Projects/higa-wargame/docs/02_design.md:224) GAS Content Serviceは`script.googleusercontent.com`へのリダイレクトを挟みます。[Google公式](https://developers.google.com/apps-script/guides/content) | 本実装前に最小疎通版をデプロイし、実際のGitHub PagesからChrome・SafariでPOST、リダイレクト追従、JSON読取を確認する。`mode:"no-cors"`は禁止。 |
| 2. LockService＋Script Propertiesは規模的に妥当だが、ロック範囲が曖昧 | 50プレイ/日なら方式自体は十分です。ただしUrlFetch中までロックすると全リクエストが直列化します。ロック失敗を「本日の上限」と返すと、一時混雑を上限到達と誤案内します。[02_design.md:269](/C:/Users/takag/Projects/higa-wargame/docs/02_design.md:269) | `getScriptLock()`を使い、カウンタ更新と状態遷移だけを短時間ロックする。必ず`finally`で解放し、Anthropic呼び出しはロック外。ロック競合は`busy`として再試行可能にする。[Google公式](https://developers.google.com/apps-script/reference/lock) |
| 3. 匿名IDは「人」ではなく「ブラウザ」の指標 | localStorageは削除・複製可能で、別端末は別ID、共用端末は同一IDです。個人上限の防御やユニークユーザー数には使えません。 | 指標名を「同一ブラウザ別日再訪率」に変更する。anonIdは分析上の近似値に限定し、API制御はサーバー発行セッションで行う。 |
| 4. 12月指標だけでは事業化判断が弱い | 200開始は主にnoteの集客力、完走率は体験品質、固定シナリオのリピートは再試行や攻略行動を測ります。いずれも法人の支払意思を直接示しません。 | 「有料法人版について具体的な面談に進んだ件数」を主指標にする。page_view→accepted_start率、流入元、役職・会社規模を補助指標として追加。リピート率は参考値へ下げる。 |
| 5. R1の試遊1回ではモデル品質を保証できない | HaikuのJSON遵守、数値範囲、固定イベント、プロンプトインジェクション耐性にはばらつきがあります。1回成功では評価できません。[02_design.md:252](/C:/Users/takag/Projects/higa-wargame/docs/02_design.md:252) | 典型・全方位・極端配分・注入文を含む10～20ケースを固定し、JSON Schema適合率、数値範囲、固定イベント、平均応答時間を評価する。モデルID自体は現時点で正しいです。[Anthropic公式](https://platform.claude.com/docs/en/about-claude/models/overview) |
| 6. GAS公開窓口の可用性は保証できない | セッション制御後も、doGetや不正POSTによるGAS実行枠の消費は完全には防げません。GASにはIP単位WAFがありません。 | 検証フェーズでは受容可能。ただし実行履歴監視、`ENABLED=false`の緊急停止スイッチ、APIキー失効手順を公開前に用意する。攻撃が観測された時点でCloudflare等を再検討する。 |

### 🟢提案

| 指摘 | 理由 | 修正案 |
|---|---|---|
| 1. インフラ刷新は不要 | 上記の信頼境界を直せば、50プレイ/日の検証にGAS＋GitHub Pagesは十分です。 | 現段階ではCloudflare、ログイン、CAPTCHAは追加しない。 |
| 2. ダッシュボード自動化は後回しでよい | データ量が小さく、問題は可視化ではなくイベント定義です。 | `COUNTUNIQUE(play_id)`等の確定集計シートだけ先に作り、自動ダッシュボードは事業化後にする。 |
| 3. 生ログより集計可能性を優先する | decision全文・AI全文は判定指標に不要で、プライバシーと容量の負担になります。 | 最初はイベント、状態、エラーコード、モデル、入出力トークン数を中心に保存。自由記述分析は必要性が出てから追加する。 |

## VERIFY Gateに追加すべき項目

現在のG1～G10／F1～F9だけでは不足します。最低限、以下が必要です。

- 実GitHub PagesからのCORS・302リダイレクト・JSON読取
- turn 2／finalの直接呼び出し拒否、偽playId・期限切れセッション拒否
- 同一リクエストの連打・通信再試行でAPI呼び出しとログが1回だけになること
- 50件同時、同一anonId 4件同時、上限直前の並列実行でカウンタ超過がないこと
- 151回目resolve、51回目final、巨大prompt、不正typeでAnthropicを呼ばないこと
- 不正JSON、`max_tokens`、refusal、429、5xx、タイムアウト時にfinalを計上しないこと
- UUID長、自由記述長、予算合計、数式注入文字列の境界テスト
- survey通信失敗→再送、二重送信、同一メール重複のテスト
- 合成ログによる12月集計テスト：重複final、start欠損、同日再プレイ、JST日跨ぎ、テストデータ除外
- 本番用シートとQA用シートの分離、`app_version`・`environment`・流入元の記録
- Anthropic側支出上限、緊急停止、APIキー失効手順の実地確認

## 修正時期の切り分け

実装前に設計変更すべきものは、サーバー側プレイ状態、promptのサーバー生成、冪等性、モデル別コール上限、入力検証、ログ定義、surveyの再送、リード定義、データ収集方針です。CORSは本実装前の最小疎通試験で確定させるべきです。

実装後・公開前QAでよいものは、並列負荷試験、異常系試験、固定ケースによるモデル品質評価、集計用合成ログ試験、ブラウザ横断試験です。

公開後でよいものは、上限値の調整、ダッシュボード化、攻撃が実際に発生した場合のWAF導入です。致命的項目を公開後対応へ回すべきではありません。

対象3ファイルは変更していません。
