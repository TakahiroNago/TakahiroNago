# 名合 貴洋｜ソフトウェアエンジニア

**ポートフォリオ：** https://art-full-stack.com/

実務では、C/C++による船舶制御システムの改修と操船システムの新規開発（リーダー）を経て、Tauri（Rust）によるロボットアーム制御パッケージと外観検査装置ソフトウェアを、プログラム担当1名として設計から実装まで担当しました（2023年10月〜2026年8月）。外観検査の画像処理では、既存のC++実装で約14秒かかっていた処理をRustで約3秒に短縮しています。

2026年11月からは、地域の商店街の組合から個人で受注したスタンプラリーのWebアプリを、要件のすり合わせから本番運用まで1名で担当しています（2026年12月運用予定）。

個人開発では、AIの提案を人間の承認と監査ログのもとで実行するセキュリティ管理プラットフォーム（SecureFlow AI）をはじめ、Next.js・PostgreSQLによる認証・権限管理を備えたWebアプリケーション、Go・gRPCによるAPI、Go・MySQLによるゲームバックエンドAPI、Rust・PostgreSQLによる入金消込API、C++画像処理エンジンのWebAssembly / gRPCからの利用、AWSへのデプロイ・監視まで取り組んでいます。LLMアプリケーション向けの入出力検査ライブラリ（llm-inspect）をRustで開発してv0.1.0をcrates.ioに公開し、Tauri本体、TauriのWebViewライブラリであるwry、RustのGUIライブラリegui、ウィンドウライブラリのwinitとtaoに提出した修正PRがマージされています（2026年11月〜12月）。

関心領域：AI機能を安全に組み込むシステム開発、AI機能のセキュリティ、Rustによる開発とOSSへの参加。

## 実務経験（2023年10月〜2026年8月）

実務と個人開発は分けて記載しています。各案件の規模・役割・技術は[ポートフォリオサイトの経歴](https://art-full-stack.com/#experience)に記載しています。

**プリント基板検査装置メーカー（2025年5月〜2026年8月、正社員）** — プログラム担当1名として設計〜実装を単独で担当

- 外観検査装置の画像認識プログラムとUIの作成：プリント基板のパターン印刷を印刷前後で比較して欠陥を検出。画像処理を約14秒から約3秒へ短縮（並列化、撮影途中からの部分処理、メモリ共有によるI/O削減）— Tauri（Rust, TypeScript, React）、C/C++、HALCON
- ロボットアーム制御パッケージの作成：基板を搬入カートから基板検査機へロード／アンロードし、検査結果に基づいて移動。基板検査機との連携も設計・開発 — Tauri（Rust, TypeScript, Vue.js）、C/C++

**SES企業（2023年10月〜2025年4月）** — 船舶制御装置メーカーに常駐

- 操船システムの新規開発（2024年3月〜2025年4月、リーダー）：要件定義・設計・開発に加え、進捗管理、GitLabの組織内への新規導入とコードレビュー・マージ。Rocky Linux 9とDockerで制御（C++）とUI（Python）を別コンテナで構成 — C/C++、Python、Docker、Rocky Linux、Ubuntu、GitLab
- 操艦システム、自動船位保持システム（DPS）、自動操船装置の改修・調整・実装（メンバー）— C/C++、Cygwin、iTron OS
- 船舶ディーゼルエンジン性能測定システムの改修・新機能追加（メンバー）— C++、C++ Builder
- 船体姿勢シミュレーターのC++からVB.NETへのリプレイス・機能追加（メンバー）— VB.NET

## 受託開発（個人で受注、2026年11月〜）

雇用されて従事した実務とは分けて記載しています。依頼主は具体名を出さずに記載しています。

**地域の商店街の組合** — 1名で要件のすり合わせ・画面デザイン・開発・本番運用を担当（各店舗への対応は商店街側）

- 商店街のスタンプラリーWebアプリ（開発中、2026年12月1日〜24日の開催に合わせて運用予定）：参加者が店舗のQRコードを読み取ってスタンプを集め（同じ店舗は日本時間で1日1回）、条件を達成すると景品の対象として自動で登録される。判定はすべてサーバー側で行い、管理画面でお知らせの送信と景品の発送・受取状況を管理 — Go、PostgreSQL、React、TypeScript、Vite、Vitest、axe-core、Docker（リポジトリは非公開）

## OSS活動（2026年12月時点）

- [tauri-apps/tauri #16506](https://github.com/tauri-apps/tauri/pull/16506)：MSIのアップグレード時に、削除されたデスクトップショートカットを再作成しないようにする修正（PR、**マージ済み** 2026年11月12日）
- [tauri-apps/wry #1935](https://github.com/tauri-apps/wry/pull/1935)：WindowsでWebViewを閉じてもドロップターゲットの登録が解除されず、ドラッグ＆ドロップのハンドラーが解放されない問題の修正（PR、**マージ済み** 2026年11月23日）
- [emilk/egui #8849](https://github.com/emilk/egui/pull/8849)：システムフォントから全角英数字・CJK約物が欠落する問題の修正（PR、**マージ済み** 2026年11月23日）
- [tauri-apps/wry #1952](https://github.com/tauri-apps/wry/pull/1952)：`set_bounds` / `bounds` の座標の扱いをmacOSとLinuxについて実測し、APIドキュメントに追記（PR、**マージ済み** 2026年11月24日）
- [tauri-apps/wry #1954](https://github.com/tauri-apps/wry/pull/1954)：macOSで親ビューの座標系が上下反転（flipped）している場合に `WebView::bounds` が誤った位置を返す問題の修正（PR、**マージ済み** 2026年11月25日）
- [rust-windowing/winit #4921](https://github.com/rust-windowing/winit/pull/4921)：Windowsで対応するキー入力がない `WM_DEADCHAR` を受け取るとパニックする問題の修正。[tauri-apps/tao #1448](https://github.com/tauri-apps/tao/pull/1448) と同じ修正をwinitに適用（PR、**マージ済み** 2026年12月21日）
- [tauri-apps/tao #1485](https://github.com/tauri-apps/tao/pull/1485)：Windowsでイベントループ内部のウィンドウに `WM_CLOSE` が送られると破棄され、イベントループが終了できなくなる問題の修正（PR、**マージ済み** 2026年12月22日）
- [tauri-apps/wry #1924](https://github.com/tauri-apps/wry/pull/1924)：Windowsで `WM_SETFOCUS` 時のWebViewへのフォーカス移動を遅延させる修正（PR、レビュー中）
- [emilk/egui #9319](https://github.com/emilk/egui/pull/9319)：Windowsでウィンドウのリサイズ中にIMEの変換が中断される問題の修正（PR、レビュー中）
- [rust-windowing/winit #4938](https://github.com/rust-windowing/winit/pull/4938)：Windowsで `Window::surface_position` が常に `(0, 0)` を返す問題の修正（PR、レビュー中）
- [hoodie/notify-rust #300](https://github.com/hoodie/notify-rust/issues/300)：Windowsで通知を表示するたびにハンドルが約3個残り、解放されない不具合（4.18.0以降）の計測結果つきの報告（Issue、対応待ち）
- [MicrosoftEdge/WebView2Feedback #5799](https://github.com/MicrosoftEdge/WebView2Feedback/issues/5799)：同一プロセス内の2つのWebView2ウィンドウを切り替えるとIMEの変換候補UIが画面左上へ外れる不具合の報告（Issue、対応待ち）

## 技術スタック

「実務で使用した」「個人開発・学習で使用した」の2つに分けています。1つの技術が両方に入ることがあります。

- **実務で使用した：** C, C++, Rust, Tauri, TypeScript, React, Vue.js, Python, VB.NET, C++ Builder, HALCON, OpenCV, Docker / Docker Compose, Linux（Rocky Linux 9, Ubuntu）, iTron OS, Cygwin, Git / GitLab, Windows
- **個人開発・学習で使用した：** Rust, C++20, TypeScript, React, Next.js, Python, Go, PHP / Laravel, Laravel Sanctum, Better Auth, axum, OpenAI API, PostgreSQL, MySQL, Redis, Prisma, OpenCV, WebAssembly, Web Worker, gRPC / Protocol Buffers, Tailwind CSS, shadcn/ui, Pest, Larastan, Vitest, Playwright, axe-core, Semgrep, Trivy, gitleaks, Docker / Docker Compose, AWS（EC2, Systems Manager, CloudWatch, SNS）, Terraform, Prometheus, Grafana, Nginx, Cloudflare Pages, Vercel, Neon, GitHub Actions

## 個人開発（2026年9月〜）

開発にはAIコーディングエージェント（Claude Code）を活用し、要件定義・設計判断・レビュー・承認は自分で行っています。

### [llm-inspect](https://github.com/TakahiroNago/llm-inspect) / [ブラウザデモ（WebAssembly）](https://takahironago.github.io/llm-inspect/)（Rust、2026年11月 v0.1.0 を crates.io に公開）

LLMアプリケーションの入力（個人情報・秘密情報・プロンプトインジェクション）と出力（JSON Schema・許可リスト・HTML・サイズ）を検査するライブラリです。CLI・WebAssemblyのブラウザデモ・axumのHTTPサービス（Docker）から同じコアを利用できます。全角文字やゼロ幅文字による回避を防ぐため、NFKC正規化と不可視文字の除去を行ったうえで照合し、検出位置は元のテキストのバイト位置へ対応付けて返します。ルールはTOMLで定義する正規表現（日本語・英語）で、Luhn検証、深刻度に応じた許可／警告／遮断の判定、マスキングに対応しています。検査結果には一致した本文を含めない設計です。

- clippy（pedantic）警告ゼロ。ユニット・プロパティテスト（proptest）、ファジング（cargo-fuzz、週次CI）、Criterionベンチマーク。GitHub ActionsでUbuntu / Windowsのテスト、wasm32ビルド、MSRV（Rust 1.85）、Dockerイメージを検証
- 検出は完全ではないことをREADMEに明記。crates.ioにv0.1.0を公開（[crates.io](https://crates.io/crates/llm-inspect) / [docs.rs](https://docs.rs/llm-inspect)）。MIT / Apache-2.0

### [payment-matching-api](https://github.com/TakahiroNago/payment-matching-api) / [ブラウザデモ（WebAssembly）](https://takahironago.github.io/payment-matching-api/)

請求（売掛金）と銀行入金の明細を突き合わせる「入金消込」のAPIサーバーです。Rust（axum・sqlx）とPostgreSQLで実装しています。振込名義のゆれ（半角カナ、法人格の略語）を正規化して取引先を特定し、合算入金や振込手数料を差し引いた入金を4つの規則で判定します。自動で消し込むのは説明が1通りに決まるときだけで、それ以外は候補を出して人が確定します。データはすべて架空で、APIサーバーに画面はなく、認証は固定のトークン1つです。判定の規則はブラウザ内デモで試せます（デモが扱うのは1回の取り込みの自動判定で、データベースを通る部分は含みません）。

- 自動確定は説明が1通りのときだけ。判定はDBに触れない純粋関数で、この性質を総当たりとの比較でプロパティテスト。どの規則で、どの請求に、なぜ消し込んだかを入金ごとに記録
- 1件の入金に有効な消込は1つまで（部分一意インデックス）、1件の請求は1回しか消し込めない（条件付きUPDATEの更新行数を検査）。取り込みはIdempotency-Keyと内容のハッシュで冪等
- 消込の状態を変える処理はadvisory lockで直列に実行し、ロックを待つのは5秒まで（超えたら503）
- 候補の確定・却下、手動消込、取消（理由つきで履歴に残す）、未消込の入金の再判定、登録の訂正（別名の削除、請求の無効化）
- 単体・プロパティテスト37件と、実際のPostgreSQLに対する結合テスト41件。9種類の操作をシードから決めた順に400回実行し、1回ごとに入金・消込・請求の間の規則をSQLで検査する整合性テストを含む
- 名義の正規化と突合の規則をI/Oのないクレートに分け、WebAssemblyにしてGitHub Pagesで公開。デモがサーバーと同じ判定をすることを、無作為に作った60通りの取り込みで比較
- SQLはsqlxのマクロでコンパイル時に検査。GitHub Actionsでfmt、clippy（警告ゼロ）、テスト、wasm32ビルド、cargo-deny、Dockerイメージの起動を確認

**処理の経路**

- 取り込み：`クライアント → axum（認証・入力検証） → トランザクション（advisory lock・重複の検査） → 突合の規則（名義の正規化・R1〜R4） → PostgreSQL`
- ブラウザデモ：`ページ → WebAssembly（サーバーと同じ規則） → 判定と理由の表示`

### [SecureFlow AI](https://github.com/TakahiroNago/secureflow-ai)

AIが業務内容の依頼文を分析してワークフロー（実行計画）を提案し、入力と出力の検査、人間の承認、実行前の再検証、改ざんを検出できる監査ログを経て実行する、組織向けのセキュリティ管理プラットフォームです。AIにはツール実行・DB・外部通信の権限を与えず、提案のみを行わせる設計にしています。Laravel・PostgreSQL・Redis・Reactで実装し、要件定義・脅威モデル・設計書・テスト戦略を文書化しながら、工程ごとにテスト・静的解析・セキュリティスキャンをCIで通して開発を進め、要件定義で定めた15項目の完成条件を根拠付きで確認してMVPを完成させました。開発環境で動作し、AIは既定でモック、実行は模擬のみです（公開デモはありません。公開環境へ移行する前に満たす条件は設計書に整理しています）。2026年11月からAWSへの公開に向けた工程（本番用コンテナイメージ、TerraformによるVPC・ALB・EC2・CloudWatch・SNS・Budgetsの定義）に着手しています（未公開）。

- 個人情報のマスキング、認証・秘密情報（APIキーなど）による停止、プロンプトインジェクションの検出（High / Critical は停止、Medium は警告、Low は記録）と、検出が完全ではないことの明示
- AIの出力をJSONスキーマ・操作の許可リスト・機密情報・HTMLで検証し、禁止操作の実行ハンドラをコード上に存在させない
- 実行する処理・使用するAI機能・対象データ・必要な権限・実行による影響を人間が確認して承認。承認は計画のSHA-256ハッシュに紐付け、自己承認は禁止、承認後の編集は再承認
- 実行前に承認ハッシュとポリシーを再検証し、Idempotency-Keyで二重実行を防止（実行は模擬のみ）
- 操作を組織ごとのハッシュチェーンで記録する監査ログ（DB関数からのみ追記、更新・削除はトリガーで禁止）と、画面・コマンドからの検証
- 組織・ユーザー・ロールに基づく認可、Sanctumによる同一オリジンのCookieセッション、DBロールの分離（所有者 / アプリ / テスト）
- Pest（セキュリティテストを独立したグループに分離）、Larastan（レベル8）、Vitest、PlaywrightによるE2E（Chromium / Firefox / WebKit）、アプリ内のセキュリティ自己診断（26ケース）
- GitHub Actionsの7つのジョブ（秘密情報スキャン、バックエンド、フロントエンド、全サービス起動、E2E、セキュリティテスト、Semgrep / Trivy）をPull Requestごとに実行し、すべて通過したものだけをmainにマージ
- Redis・PostgreSQL・workerの実際の障害を再現する検証スクリプトと、変異試験によるテストの有効性の確認
- 変更してはならない安全原則を明文化したうえで、AIコーディングエージェントを活用して開発

**提案から実行までの経路**

- 分析：`ブラウザ → Nginx → Laravel API（認証・CSRF・認可） → 入力検査（マスキング・秘密情報・インジェクション検出） → worker → AI（提案のみ。既定はモック） → 出力検証（スキーマ・許可リスト・機密情報・HTML除去） → PostgreSQL`
- 承認と実行：`申請者の依頼 → 管理者の承認（SHA-256ハッシュに紐付け。自己承認は不可） → 実行前の再検証（ハッシュ・ポリシー・Idempotency-Key） → 模擬実行 → 監査ログ（ハッシュチェーン）`

### [Mini Game Backend](https://github.com/TakahiroNago/mini-game-backend)

デイリー報酬・アイテム使用・ランキングなどのゲーム向けAPIをGo・MySQLで実装し、React製の運営管理画面を付けたものです。報酬の二重取得やアイテムの二重消費をアプリ側の事前チェックに頼らず、DBのUNIQUE制約と条件付きUPDATEで防ぎ、100並行の報酬取得などの並行テストを実際のMySQLに対してCIで毎回実行しています。Docker Composeで動作します（公開デモはありません）。

- 報酬の二重取得はUNIQUE制約、アイテムの二重消費は条件付きUPDATE、冪等性は(player_id, idempotency_key)のUNIQUEで保証
- プレイヤーを変更するすべてのトランザクションで最初にplayers行をFOR UPDATEし、ロック順序を統一（開発中に50並行で43件のデッドロックを再現し、ゼロに）
- 100並行の報酬取得・50並行のアイテム使用・20並行の同一キー再送を、DBの最終状態まで検証するテストをCIで毎回実行（-race付き）
- bcryptとJWT（algを固定し、jtiの失効表でログアウト）、管理APIのロール認可、二段のレート制限、ボディサイズの上限、CORSの許可リスト、セキュリティヘッダと、それぞれのセキュリティテスト
- 管理操作の監査ログを変更と同じトランザクションで記録
- request_id付きのJSONログ、Prometheusのメトリクス、プロビジョニング済みのGrafanaダッシュボード
- GitHub Actionsの3ジョブ（Go・フロントエンド・全サービス起動の疎通確認）、graceful shutdown、本番設定の強制チェック

**リクエストの経路**

- ゲームAPI：`クライアント → ミドルウェア（レート制限・ボディ上限・JWT検証） → Go API（chi） → トランザクション（playersをFOR UPDATE → 条件付きUPDATE） → MySQL（UNIQUE制約）`
- 運営管理：`管理画面（React） → nginx（同一オリジンで中継） → Go API（adminロールのみ） → MySQL（変更と監査ログを同一トランザクションで記録）`

### [ProjectFlow](https://github.com/TakahiroNago/project-management-app) / [デモ（登録せずに試せます）](https://projectflow.art-full-stack.com/login)

個人開発者・小規模チーム（2〜10人）向けのプロジェクト管理Webアプリケーションです。プロジェクト単位でタスクを管理し、進捗・優先度・期限を把握できます。Next.js（App Router）とPostgreSQLで実装して本番公開しており、認証・権限管理・ユーザー間のデータ分離に加え、単体・統合・E2Eテスト、承認付きのデプロイ、本番DBの自動バックアップまで整えています。

- カンバンボード（未着手 / 進行中 / 完了）のドラッグ＆ドロップによる列の移動・並べ替え（マウス・タッチ・キーボード対応）
- プロジェクトの検索・絞り込み・並べ替えと進捗率表示、ダッシュボード、タスクの期限切れ・期限間近の表示
- メンバー管理、タスクへのコメントと更新履歴、ダークモード・レスポンシブ対応
- Better Authによるメール＋パスワード認証、メールでのパスワード再設定、登録不要のデモ（サンプルデータ入りの一時アカウントを1〜2日後に自動削除）
- Owner / Memberの権限管理とユーザー間のデータ分離（所属外のプロジェクトは404として扱う）、nonce付きCSP、認証APIのレート制限
- 権限表・進捗率・日付判定などのビジネスロジックを純粋関数として分離
- PostgreSQL・Prismaによるトランザクション処理と、「各プロジェクトのOwnerはちょうど1人」のDBトリガーによる保証
- Vitest（単体・統合）、Playwright（E2E）、axe-core（全主要画面でのWCAG 2.1 AAの自動チェック）によるテストと、GitHub ActionsによるCI
- Vercel・Neon・Resendでの本番運用と、手動実行・承認付きのGitHub Actionsワークフローによるマイグレーション・デプロイ
- GitHub Actionsによる本番DBの毎日のバックアップ（`pg_dump`、空のDBへの復元による検証、GnuPGでの暗号化、Cloudflare R2での保管）

**リクエストの経路**

- 入口：`ブラウザ → proxy.ts（Cookieが無ければ/loginへ誘導するだけ）`
- 読み取り：`ブラウザ → Server Components → requireUser()（DBでセッション検証） → queries.ts → Prisma → PostgreSQL`
- 更新：`ブラウザ → Server Actions → 認証 → Zod検証 → service.ts（認可＋トランザクション） → Prisma`
- 認証：`ブラウザ → /api/auth/*（Better Auth）`

### [SVG App](https://github.com/TakahiroNago/svg-app) / [Webフロントエンド](https://github.com/TakahiroNago/svg-web) / [デモ（ブラウザ内変換）](https://svg.art-full-stack.com/)

ラスター画像をSVGに変換するWebアプリケーションです。C++20とOpenCVで実装した変換エンジンを、ブラウザ内のWebAssemblyと、Go REST APIからgRPC経由で呼び出すサーバー側の、2つの経路から利用できる構成にしています。サーバー側変換のAWS版は2026年12月に公開を終了しており、AWSに関する項目は公開していたときの構成です。

- C++20・OpenCVによる減色（Lab色空間でのk-means）、輪郭抽出、SVG生成
- 変換コアをCLIから分離し、WebAssemblyとgRPCサーバーで共通利用
- React・TypeScriptによるWebインターフェースと、ブラウザ内変換でのWeb Workerによる処理
- 400万画素を超える画像の自動縮小と、サーバー送信前のメタデータ除去
- Go REST APIとC++ gRPCサーバーの連携、Protocol Buffersによるサービス定義
- AWS EC2上でのDocker Composeによるサービス管理と、NginxによるHTTPS終端
- Cloudflare Pagesでのブラウザ内変換版の公開
- GitHub ActionsによるCI（バックエンド：proto・Go・C++・統合テスト、フロントエンド：lint・型チェック・Vitest・本番ビルド）と、AWS Systems Manager経由の自動デプロイ
- CloudWatchによるEC2監視と、SNSによるメール通知

**2つの変換経路**

- ブラウザ内変換：`React / TypeScript → Web Worker → WebAssembly → C++ / OpenCV`
- サーバー側変換：`React / TypeScript → Nginx → Go REST API → gRPC → C++ / OpenCV`

### [PaintMix](https://github.com/TakahiroNago/paint-mix-app) / [デモ](https://paint.art-full-stack.com/)

絵の具の混色をシミュレーションするWebアプリケーションです。

- React・TypeScriptによるUI設計と型安全な実装
- Mixboxを利用した混色処理
- 日本語・英語のUI
- 混色処理と画面のテスト

### [ZEN — 心の庵](https://github.com/TakahiroNago/zen-app) / [デモ](https://zen.art-full-stack.com/ja)

禅の考え方を参考にしたAI相談アプリケーションです。Laravel・PHPで、企画・設計・実装から、テスト、本番環境へのデプロイ・運用まで一貫して開発しています。

- OpenAI APIとの連携と、応答方針を制御するプロンプト設計
- 過去の相談のトピック分類・要約を活用した対話
- 個人情報と思われる記述の検出と、伏せ字の提案
- AI APIの予算を守るための段階的な利用上限と、ゲストの試用回数のIPアドレス単位の制限
- Stripe決済の導入と、Webhook・契約状態の管理
- Googleログイン、日本語・英語のUI
- GitHub Actionsによるテスト・ビルド・VPSへの自動デプロイ

### [soul_search](https://github.com/kredo-school/soul_search)（2023年4月〜5月）

プログラミングスクールKredoでチーム開発したLaravel製のSNSアプリケーションです（英語での受講・開発。公開デモはありません）。

## リンク

- [ポートフォリオサイト](https://art-full-stack.com/)
- [GitHub Repositories](https://github.com/TakahiroNago?tab=repositories)
