# Pixcuria Studio Privacy Policy / プライバシーポリシー

[日本語](#日本語) | [English](#english)

## 日本語

**制定・最終更新日：2026年12月22日**

### 1. 適用範囲

64labo（以下「開発者」）が提供するWindowsアプリ「Pixcuria Studio」（以下「本アプリ」）、公式の任意追加プラグインおよび関連するサポート窓口における情報の取扱いについて説明します。本アプリは、画像管理・編集と、利用者自身のComfyUI環境による画像生成を支援するアプリです。

### 2. 本アプリが取り扱う情報と利用目的

本アプリの基本機能の利用に、開発者のサービスへのアカウント登録は必要ありません。本アプリには、開発者へ利用状況を自動送信するアクセス解析、広告追跡、テレメトリ、クラッシュレポートの送信機能はありません。

本アプリは、利用者の操作に応じて以下の情報にアクセスし、処理します。

| 情報 | 利用目的 |
| --- | --- |
| 登録したプロジェクトのフォルダー、ファイル名、保存場所、画像および画像メタデータ | 画像の閲覧、整理、編集、検索、書き出し |
| プロンプト、参照画像、ワークフロー、生成設定（モデル名、シード等）、生成画像および生成履歴 | ComfyUIによる画像生成、生成状況の確認、履歴の再利用 |
| 画面・機能の設定、プロジェクト登録情報、生成キュー、操作履歴、診断情報 | 設定の復元、処理の継続、動作改善のための端末内診断 |

これらの情報には、利用者が選択した素材によって個人情報が含まれる場合があります。必要なファイルのみを選択し、第三者の個人情報を扱う場合は、必要な権利や許可を得てください。

### 3. 保存場所と安全管理

画像や制作データは、利用者が選択したフォルダー、本アプリのプロジェクト管理フォルダー（`.pixcuriastudio`）、またはWindowsのユーザープロファイル内（例：`%LOCALAPPDATA%\PixcuriaStudio`、`%LOCALAPPDATA%\PixcuriaStudio.Wpf`）に、画像、JSON、SQLiteデータベース等の形式で保存されます。診断情報も端末内に保存されます。

開発者が提供するクラウドへの自動アップロードや同期は行いません。本アプリはWindowsのファイルアクセス権限を利用します。制作ファイルや管理データに本アプリ独自の暗号化を一律に適用する機能はないため、必要に応じてWindowsのディスク暗号化、アカウント保護、アクセス権限等で保存先を保護してください。

### 4. ComfyUIおよび任意の外部機能

- **ComfyUI連携**：利用者が生成や比較等の機能を使用すると、同じPCの指定されたComfyUIのHTTP(S) APIおよびWebSocketに、プロンプト、ワークフロー、生成パラメーター、処理識別子、必要に応じて選択した参照画像とファイル名を送信します。本アプリは、生成結果、履歴、モデル一覧、システム情報や処理状況等を受信・参照します。ComfyUIが入力画像、生成画像、履歴等を独自に保存する場合があります。本アプリがそれらを開発者のサーバーへ送信することはありません。ComfyUIのカスタムノード、モデル、外部API等が行う処理や通信は、利用者の環境と各提供元の仕様に従います。
- **モザイク自動検出プラグイン**：有効にして利用した場合、利用者が設定したローカルのPython実行環境に対象画像や処理に必要な情報を渡します。手動の枠編集や本体の画像加工は端末上で行います。
- **WebUIプラグイン**：利用者が開始した場合に限り、PC上のローカルWebサーバーを利用できます。画像やプロジェクト情報、プロンプト、キューの状態等を、認証されたブラウザーとの間で機能に必要な範囲でやり取りします。サーバーはループバックアドレスで待ち受け、操作用トークンによってAPIへのアクセスを制限します。ブラウザーはセッションストレージに操作用トークン、ローカルストレージに選択プロジェクトの識別子を保存します。利用者がTailscale Serveを別途設定した場合、許可したHTTPS接続を通じて自身の他の端末から利用できます。Tailscaleのアカウント情報やサービス利用情報は同社の取扱いに従います。操作用URLやトークンを第三者と共有しないでください。
- **外部への書き出し・共有**：画像の書き出し、クリップボードやドラッグ＆ドロップ等により、利用者が指定した保存先や外部アプリへデータを渡す場合があります。渡した情報は、その保存先・外部アプリの取扱いに従います。

第三者のサービスや追加ソフトウェアを利用する場合は、それぞれのプライバシーポリシーや設定もご確認ください。

### 5. サポート、通報、Microsoft Store

不具合報告や機能要望は、利用者自身が投稿する[公式GitHub Issues](https://github.com/64labo/PixcuriaStudio-Support/issues)で受け付けます。開発者は、投稿者のGitHubユーザー名、投稿内容、添付資料、アプリのバージョンや環境情報等を、問い合わせへの回答、問題の調査・修正、要望への対応に利用します。

GitHub Issuesは公開されます。個人情報、認証情報、非公開の画像・プロンプト、診断ログ等の機密情報を投稿しないでください。非公開での連絡が必要な場合は、公開Issueに機密情報を含めず、連絡方法をお問い合わせください。

AI生成コンテンツの通報は専用メール窓口を準備中です。開設後は、通報者の連絡先、報告内容および任意の資料を、報告の確認、調査、適切な対応および返信のために利用します。窓口は[サポートページ](https://github.com/64labo/PixcuriaStudio-Support)に掲載します。

Microsoft Storeから入手・購入する場合、Microsoftがアカウント、購入、支払い、ストアの利用等に関する情報を取り扱う場合があります。現在の本アプリは、クレジットカード番号やストアアカウントのパスワードを直接取得する機能を備えていません。MicrosoftおよびGitHubによる情報の取扱いについては、それぞれのプライバシーポリシーをご参照ください。

- [Microsoft プライバシー ステートメント](https://privacy.microsoft.com/ja-jp/privacystatement)
- [GitHub プライバシー ステートメント](https://docs.github.com/ja/site-policy/privacy-policies/github-general-privacy-statement)
- [Tailscale プライバシーポリシー（英語）](https://tailscale.com/privacy-policy)

### 6. 開発者による情報の提供・保持

開発者は、問い合わせや通報により受領した情報を販売したり、広告追跡やAIモデルの学習に利用したりしません。問い合わせ・通報対応のために必要な範囲でGitHubやメールサービス等を利用し、法令に基づく場合、本人の同意がある場合、または法令上認められる場合に必要な情報を提供することがあります。

開発者が受領した情報は、問い合わせ・通報への対応、記録の管理、法令上の義務に必要な期間保管し、不要になった情報は合理的な範囲で削除します。GitHubの公開投稿等は、各サービスの保存・削除に関する仕様や方針にも従います。

### 7. 利用者による管理とお問い合わせ

利用者は、本アプリの画面やエクスプローラーを通してプロジェクトの制作データを閲覧・管理・書き出し・削除できます。ComfyUIや任意のプラグインの利用を中止し、WebUIを停止し、ブラウザーの保存データを消去することもできます。

アンインストールしても、制作フォルダー、外部ComfyUIのデータ、書き出したファイル、一部の設定やブラウザー内の情報が残る場合があります。不要な情報は、必要なデータをバックアップした上で、各保存先で管理してください。プロジェクトの登録解除は、元の制作ファイルを削除する操作ではありません。

開発者が取り扱う個人情報について、アクセス・開示、訂正、削除、利用停止等の請求や苦情・お問い合わせを、適用される法令に従って受け付けます。問い合わせ先は[Pixcuria Studio公式サポート](https://github.com/64labo/PixcuriaStudio-Support)です。公開Issueに個人情報を記載せず、非公開の連絡方法をお問い合わせください。法令上必要な情報や手続については、適用される法令に従って対応します。

### 8. ポリシーの変更

本アプリの機能や情報の取扱いが変わる場合、本ポリシーを更新します。変更内容と更新日は本ページで公開し、必要に応じて利用者への通知または同意の取得を行います。

[English](#english)

## English

**Effective and last updated: December 22, 2026**

### 1. Scope

This Privacy Policy describes how information is handled by Pixcuria Studio (the “App”), a Windows application provided by 64labo (the “Developer”), its official optional plugins, and its related support channels. The App supports image management, editing, and image generation through the user's own ComfyUI environment.

### 2. Information handled by the App and purposes

The core App does not require registration for a Developer-operated account. The current App does not include automatic usage analytics, advertising trackers, telemetry uploads, or crash reports sent to the Developer.

The App accesses and processes the following information as needed for user-requested operations.

| Information | Purpose |
| --- | --- |
| Registered project folders, file names, storage paths, images, and image metadata | Viewing, organizing, editing, searching, and exporting images |
| Prompts, reference images, workflows, generation settings (including model names and seeds), generated images, and generation history | Generating images through ComfyUI, checking progress, and reusing generation history |
| Interface and feature preferences, project registration information, generation queues, operation history, and diagnostic information | Restoring preferences, resuming processing, and diagnosing performance locally |

Depending on the materials you select, this information may include personal information. Select only the files required for your task and obtain any necessary rights or permissions when handling another person's personal information.

### 3. Storage and safeguards

Images and production data are stored in folders you select, the App's project management folders (`.pixcuriastudio`), or your Windows user profile (for example, `%LOCALAPPDATA%\PixcuriaStudio` and `%LOCALAPPDATA%\PixcuriaStudio.Wpf`), in formats such as images, JSON, and SQLite databases. Diagnostic information is also stored locally.

The App does not automatically upload or synchronize this data to a Developer-operated cloud. It relies on Windows file access permissions. The App does not uniformly apply its own encryption to production files or management data. Where appropriate, protect your storage locations using Windows disk encryption, account protection, and access permissions.

### 4. ComfyUI and optional external functionality

- **ComfyUI integration:** When you use generation or comparison features, the App sends prompts, workflows, generation parameters, processing identifiers, and, when needed, selected reference images and their file names to the configured same-PC ComfyUI HTTP(S) API and WebSocket. The App receives or accesses generation results, history, model lists, system information, and processing status. ComfyUI may independently retain inputs, generated images, and history. The App does not send this information to the Developer's servers. Processing and communications performed by ComfyUI custom nodes, models, external APIs, or similar components depend on your environment and their respective providers.
- **Mosaic detection plugin:** If enabled and used, the App passes selected image information necessary for processing to the local Python environment you configure. Manual region editing and the core App's image processing take place on your device.
- **WebUI plugin:** If you start it, a local web server on your PC exchanges images, project information, prompts, queue status, and other necessary data with the authenticated browser. It listens on a loopback address and restricts API access using an access token. The browser stores the access token in session storage and the selected project identifier in local storage. If you separately configure Tailscale Serve, you can access the WebUI from your other devices using an authorized HTTPS connection. Tailscale handles its own account and service information under its privacy practices. Keep the access URL and token private.
- **Export and sharing:** When exporting images, using the clipboard, or using drag and drop, information may be transferred to destinations or external applications you choose. Information transferred there is subject to their handling practices.

Please also review the privacy policies and settings of any third-party services or additional software you use.

### 5. Support, reports, and Microsoft Store

Bug reports and feature requests are accepted through [the official GitHub Issues](https://github.com/64labo/PixcuriaStudio-Support/issues), where you submit them yourself. The Developer uses your GitHub username, submitted content, attachments, App version, system environment information, and similar information to respond to inquiries, investigate and fix issues, and address feature requests.

GitHub Issues are public. Do not post personal information, credentials, private images or prompts, sensitive diagnostic logs, or other confidential information. If private communication is needed, ask for an appropriate contact method without including sensitive details in a public issue.

A dedicated email address for AI-generated content reports is being prepared. Once available, the Developer will use the reporter's contact information, report content, and any voluntarily supplied materials to review, investigate, take appropriate action, and respond to reports. The address will be published on the [support page](https://github.com/64labo/PixcuriaStudio-Support).

If you obtain or purchase the App through Microsoft Store, Microsoft may process account, purchase, payment, and Store usage information. The current App does not directly collect credit card numbers or Store account passwords. For information about processing by Microsoft and GitHub, refer to their respective privacy statements.

- [Microsoft Privacy Statement](https://privacy.microsoft.com/en-us/privacystatement)
- [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)
- [Tailscale Privacy Policy](https://tailscale.com/privacy-policy)

### 6. Disclosure and retention by the Developer

The Developer does not sell information received through support or reports, or use it for advertising tracking or AI model training. The Developer uses services such as GitHub and email providers as needed to handle inquiries and reports. Information may also be disclosed when required by law, with your consent, or when otherwise permitted by applicable law.

The Developer retains information received for as long as necessary to handle inquiries and reports, maintain relevant records, and comply with legal obligations, and deletes information no longer needed to the extent reasonably practicable. Public GitHub posts and similar records are also subject to the relevant service's retention and deletion practices.

### 7. Your controls and contact

You can view, manage, export, and delete project production data through the App or Windows File Explorer. You can stop using ComfyUI or optional plugins, stop the WebUI, and clear browser storage.

Uninstalling the App may leave production folders, external ComfyUI data, exported files, some settings, or browser data. Manage unwanted information in its respective storage location after backing up data you intend to keep. Unregistering a project does not delete its original production files.

You may request access to, disclosure of, correction of, deletion of, or suspension of use of personal information handled by the Developer, or raise inquiries and complaints, in accordance with applicable law. Contact [Pixcuria Studio official support](https://github.com/64labo/PixcuriaStudio-Support). Ask for a private contact method without posting personal information in a public issue. The Developer will address legally required information and procedures in accordance with applicable law.

### 8. Changes to this Policy

This Policy will be updated when the App's features or information handling practices change. Changes and the revision date will be published on this page, and users will be notified or asked for consent as required.

[日本語](#日本語)
