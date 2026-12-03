rclone 導入・設定マニュアル（Google Drive／フォルダ ID 指定）
rclone をインストールし、Google Drive の 特定フォルダ（フォルダ ID 指定） をルートとして使えるように設定するための手順書です。

重要

このマニュアルでは、マイドライブ全体ではなく、指定したフォルダだけを rclone のルート（gdrive:）として扱います。 そのため、誤操作の範囲を指定フォルダの中だけに抑えられます。

目次
前提条件
rclone のインストール
Google Cloud で OAuth クライアント ID を作成（推奨）
対象フォルダの フォルダ ID を確認
rclone の設定（リモート作成）
フォルダ ID の設定
動作確認
基本的な使い方
設定ファイルとセキュリティ
トラブルシューティング
参考リンク
1. 前提条件
項目	内容
対応 OS	macOS / Linux / Windows
必要なアカウント	対象フォルダにアクセスできる Google アカウント
必要な権限	対象フォルダへの 編集者 以上の権限（読み取りのみなら閲覧者でも可）
必要な情報	対象フォルダの フォルダ ID（手順 4 で確認）
ブラウザ	OAuth 認証で使用（ヘッドレス環境は 10-3 を参照）
このマニュアルで使う名前は次のとおりです。必要に応じて読み替えてください。

名前	例	説明
リモート名	gdrive	rclone 内での接続名
フォルダ ID	1AbCdEfGhIjKlMnOpQrStUvWxYz012345	対象フォルダの ID（ダミー）
2. rclone のインストール
2-1. macOS
方法 A：公式インストールスクリプト（推奨）

sudo -v ; curl https://rclone.org/install.sh | sudo bash
方法 B：Homebrew

brew install rclone
注記

Homebrew 版の rclone は rclone mount（ドライブとしてマウントする機能）に対応していません。 マウントを使う場合は、方法 A の公式版を使ってください。マウントにはさらに macFUSE が必要です。

2-2. Linux
sudo -v ; curl https://rclone.org/install.sh | sudo bash
ディストリビューションのパッケージ（apt install rclone など）は古いことが多いため、公式スクリプトをおすすめします。

2-3. Windows
方法 A：winget（推奨）

winget install Rclone.Rclone
方法 B：手動インストール

rclone ダウンロードページ から Windows 版の zip をダウンロード
解凍した rclone.exe を任意のフォルダ（例：C:\rclone）に配置
そのフォルダを環境変数 Path に追加
2-4. インストールの確認
rclone version
次のようにバージョンが表示されれば成功です。

rclone v1.xx.x
- os/version: ...
- os/arch: ...
3. Google Cloud で OAuth クライアント ID を作成（推奨）
rclone の組み込みクライアント ID は世界中のユーザーで共有されているため、API の呼び出し制限に引っかかりやすく、速度が落ちることがあります。 独自のクライアント ID を作成することを強くおすすめします。

ヒント

少しだけ試したい場合は、この手順を飛ばしても動きます。 その場合は 手順 5 で client_id と client_secret を空欄のままにしてください。

3-1. プロジェクトの作成
Google Cloud Console にログイン
画面上部のプロジェクト選択 → 新しいプロジェクト
プロジェクト名（例：rclone）を入力して 作成
3-2. Google Drive API の有効化
左メニュー API とサービス → ライブラリ
Google Drive API を検索して選択
有効にする をクリック
3-3. OAuth 同意画面の設定
API とサービス → OAuth 同意画面（Google Auth Platform と表示される場合もあります）

アプリ名（例：rclone）、サポートメール、デベロッパーの連絡先を入力

対象（ユーザーの種類）を選択

種類	使う場面
内部	Google Workspace の組織内ユーザーだけが使う場合（推奨）
外部	個人の Gmail アカウントなどで使う場合
データアクセス（スコープ） で次のスコープを追加

https://www.googleapis.com/auth/drive
「外部」を選んだ場合は テストユーザー に自分の Google アカウントを追加

警告

「外部」かつ公開ステータスが テスト のままだと、認証トークンが 7 日で失効 します。 長く使う場合は、アプリを公開（本番環境へ移行）してください。「内部」の場合はこの制限はありません。

3-4. OAuth クライアント ID の作成
API とサービス → 認証情報（または クライアント）

認証情報を作成 → OAuth クライアント ID

アプリケーションの種類：デスクトップ アプリ

名前（例：rclone）を入力して 作成

表示された次の 2 つを控える

項目	形式
クライアント ID	xxxxxxxx.apps.googleusercontent.com
クライアント シークレット	GOCSPX-xxxxxxxx
注意

クライアント シークレットは GitHub などに絶対にコミットしないでください。

4. 対象フォルダの フォルダ ID を確認
ブラウザで Google Drive を開く
対象のフォルダを開く
アドレスバーの URL の、folders/ の後ろの文字列がフォルダ ID です
https://drive.google.com/drive/folders/1AbCdEfGhIjKlMnOpQrStUvWxYz012345
URL の部分	内容
https://drive.google.com/drive/folders/	固定部分
1AbCdEfGhIjKlMnOpQrStUvWxYz012345	フォルダ ID
注記

URL の末尾に ?usp=sharing などが付いている場合、? から後ろはフォルダ ID に含めません。

フォルダの場所による違い
フォルダの場所	設定する項目
マイドライブ内のフォルダ	root_folder_id
「共有アイテム（共有されたフォルダ）」	root_folder_id
共有ドライブ内のフォルダ	team_drive（共有ドライブ ID）＋ root_folder_id
共有ドライブそのもの	team_drive（共有ドライブ ID）のみ
共有ドライブの ID は、共有ドライブのトップを開いたときの URL（folders/ の後ろ）で確認できます。

5. rclone の設定（リモート作成）
ヒント

対話形式が面倒な場合は、5-2. コマンド 1 行で作成 を使うと、フォルダ ID の設定まで一度に済みます。

5-1. 対話形式で作成する方法
rclone config
以下のように入力していきます（> の後ろが入力内容です）。

No remotes found, make a new one?
n) New remote
s) Set configuration password
q) Quit config
n/s/q> n

Enter name for new remote.
name> gdrive

Option Storage.
Type of storage to configure.
Storage> drive
注記

Storage> には一覧の番号を入力することもできますが、番号はバージョンによって変わるため drive と文字で入力するのが確実です。

Option client_id.
client_id> （手順 3 で作成したクライアント ID。省略する場合は空欄で Enter）

Option client_secret.
client_secret> （手順 3 で作成したクライアント シークレット。省略する場合は空欄で Enter）

Option scope.
Choose a number from below, or type in your own value.
 1 / Full access all files, excluding Application Data Folder.
   \ (drive)
 ...
scope> 1
重要

スコープは必ず 1（drive） を選んでください。 drive.file を選ぶと、rclone 以外で作成された既存ファイルが見えません。 既存フォルダを扱う今回の用途では使えません。

Option service_account_file.
service_account_file> （空欄で Enter）

Edit advanced config?
y) Yes
n) No (default)
y/n> n
注記

フォルダ ID（root_folder_id）は「advanced config（詳細設定）」の中にあります。 ここで y を選んで入力することもできますが、項目が多いため、このマニュアルでは 手順 6 で後から設定 します。

Use web browser to automatically authenticate rclone with remote?
y) Yes (default)
n) No
y/n> y
ブラウザが自動で開くので、対象の Google アカウントでログインし、アクセスを 許可 します。 ブラウザに Success! と表示されたら、ターミナルに戻ります。

Configure this as a Shared Drive (Team Drive)?
y) Yes
n) No (default)
y/n> n
注記

対象フォルダが 共有ドライブ内 にある場合は y を選び、一覧から該当の共有ドライブを選択してください。

Keep this "gdrive" remote?
y) Yes this is OK (default)
e) Edit this remote
d) Delete this remote
y/e/d> y

e) Edit existing remote
n) New remote
...
q) Quit config
e/n/d/r/c/s/q> q
5-2. コマンド 1 行で作成する方法
対話形式の代わりに、次のコマンドでもリモートを作成できます。フォルダ ID もまとめて設定されます。

マイドライブ内・共有されたフォルダの場合

rclone config create gdrive drive \
  client_id="xxxxxxxx.apps.googleusercontent.com" \
  client_secret="GOCSPX-xxxxxxxx" \
  scope="drive" \
  root_folder_id="1AbCdEfGhIjKlMnOpQrStUvWxYz012345"
共有ドライブ内のフォルダの場合

rclone config create gdrive drive \
  client_id="xxxxxxxx.apps.googleusercontent.com" \
  client_secret="GOCSPX-xxxxxxxx" \
  scope="drive" \
  team_drive="0AbCdEfGhIjKlUk9PVA" \
  root_folder_id="1AbCdEfGhIjKlMnOpQrStUvWxYz012345"
実行するとブラウザが開くので、ログインして許可してください。 この方法を使った場合、手順 6 は不要です。手順 7 に進んでください。

ヒント

Windows（PowerShell）では、行末の \ を `（バッククォート）に置き換えるか、1 行で入力してください。

6. フォルダ ID の設定
作成したリモート gdrive に、フォルダ ID を設定します。

rclone config update gdrive root_folder_id 1AbCdEfGhIjKlMnOpQrStUvWxYz012345
設定内容を確認します。

rclone config show gdrive
次のように root_folder_id が含まれていれば OK です。

[gdrive]
type = drive
client_id = xxxxxxxx.apps.googleusercontent.com
client_secret = GOCSPX-xxxxxxxx
scope = drive
root_folder_id = 1AbCdEfGhIjKlMnOpQrStUvWxYz012345
token = {"access_token":"...","token_type":"Bearer",...}
ヒント

設定ファイルを変えずに一時的に別フォルダを使う こともできます。

rclone lsd gdrive: --drive-root-folder-id 別のフォルダID
または、接続文字列で指定することもできます。

rclone lsd "gdrive,root_folder_id=別のフォルダID:"
7. 動作確認
7-1. フォルダ一覧の表示
rclone lsd gdrive:
対象フォルダの 中にあるサブフォルダ が表示されれば成功です。

注記

マイドライブ直下のフォルダが表示される場合は、フォルダ ID が正しく設定されていません。手順 6 を確認してください。

7-2. ファイル一覧の表示
# 直下のファイルとフォルダ
rclone lsf gdrive:

# サブフォルダも含めたファイル一覧（サイズ付き）
rclone ls gdrive:
7-3. テストファイルのアップロード
echo "rclone test" > rclone-test.txt
rclone copy rclone-test.txt gdrive:
rclone lsf gdrive:
Google Drive の画面で、対象フォルダの中に rclone-test.txt ができていることを確認してください。 確認後、テストファイルを削除します。

rclone deletefile gdrive:rclone-test.txt
8. 基本的な使い方
8-1. よく使うコマンド
やりたいこと	コマンド
フォルダ一覧	rclone lsd gdrive:
ファイル一覧	rclone lsf gdrive:
ローカル → Drive にコピー	rclone copy ./local-dir gdrive:backup
Drive → ローカルにコピー	rclone copy gdrive:backup ./local-dir
同期（コピー先を同じ内容にする）	rclone sync ./local-dir gdrive:backup
フォルダ作成	rclone mkdir gdrive:new-folder
ファイル削除	rclone deletefile gdrive:path/to/file
使用容量の確認	rclone size gdrive:
差分チェック	rclone check ./local-dir gdrive:backup
8-2. 推奨オプション
rclone copy ./local-dir gdrive:backup \
  --progress \
  --transfers 4 \
  --checkers 8 \
  --log-file rclone.log \
  --log-level INFO
オプション	説明
--progress（-P）	進捗を表示
--transfers N	同時転送数（Google Drive では 4 前後が目安）
--checkers N	同時チェック数
--log-file	ログをファイルに出力
--log-level	ログの詳細度（DEBUG / INFO / NOTICE / ERROR）
--dry-run（-n）	実際には実行せず、何が起きるかだけを表示
--exclude "*.tmp"	指定したパターンを除外
8-3. sync を使うときの注意
注意

rclone sync は、コピー先にあってコピー元にないファイルを削除 します。 実行前に、必ず --dry-run で結果を確認してください。

# 1. まず確認
rclone sync ./local-dir gdrive:backup --dry-run

# 2. 問題なければ実行
rclone sync ./local-dir gdrive:backup --progress
削除されたファイルは、通常 Google Drive の ゴミ箱 に移動します（--drive-use-trash=true が既定値）。

8-4. マウント（任意）
Google Drive のフォルダを、ローカルのフォルダのように扱えます。

# macOS / Linux
mkdir -p ~/gdrive
rclone mount gdrive: ~/gdrive --vfs-cache-mode writes

# Windows（ドライブレター G: にマウント）
rclone mount gdrive: G: --vfs-cache-mode writes
OS	事前に必要なもの
macOS	macFUSE（公式版 rclone が必要）
Linux	fuse3（例：sudo apt install fuse3）
Windows	WinFsp
マウントを解除するには、Ctrl + C を押すか、別のターミナルで次を実行します。

# macOS
umount ~/gdrive

# Linux
fusermount -u ~/gdrive
9. 設定ファイルとセキュリティ
9-1. 設定ファイルの場所
rclone config file
OS	既定の場所
macOS / Linux	~/.config/rclone/rclone.conf
Windows	%APPDATA%\rclone\rclone.conf
9-2. 設定ファイルの取り扱い
注意

rclone.conf には アクセストークン と クライアント シークレット が含まれます。 この情報があれば、誰でも対象の Google Drive にアクセスできてしまいます。

GitHub などのリポジトリに 絶対にコミットしない
メールやチャットで送らない
ほかの人と共有しない
リポジトリ内で作業する場合は、.gitignore に次を追加しておくと安全です。

rclone.conf
*.conf
9-3. 設定ファイルの暗号化（任意）
設定ファイル自体をパスワードで暗号化できます。

rclone config
s) Set configuration password
e/n/d/r/c/s/q> s

a) Add Password
a/q> a
注記

暗号化すると、rclone を実行するたびにパスワードの入力が必要になります。 自動実行（cron など）で使う場合は、環境変数 RCLONE_CONFIG_PASS などで渡す方法を検討してください。

9-4. アクセスの取り消し
PC の紛失時や、rclone を使わなくなったときは、次のページから rclone へのアクセス権を削除してください。

Google アカウント → サードパーティ製のアプリとサービス
10. トラブルシューティング
10-1. マイドライブ全体が表示される
rclone config show gdrive で root_folder_id が設定されているか確認
フォルダ ID の前後に空白や ?usp=sharing などが含まれていないか確認
10-2. 何も表示されない／ファイルが見えない
原因	対処
スコープが drive.file になっている	rclone config update gdrive scope drive を実行後、rclone config reconnect gdrive: で再認証
共有ドライブ内のフォルダなのに team_drive が未設定	rclone config update gdrive team_drive 共有ドライブID を実行
ログインしたアカウントにフォルダの権限がない	Google Drive の共有設定を確認
フォルダ ID が間違っている	手順 4 を再確認
10-3. ブラウザがないサーバーで認証したい
サーバー側で rclone config を実行し、Use web browser to automatically authenticate? で n を選択

表示されたコマンドを、ブラウザがある PC で実行

rclone authorize "drive" "（サーバーに表示された文字列）"
PC のブラウザで認証後、ターミナルに表示されたトークン（eyJ... などの文字列）をコピー

サーバー側の config_token> に貼り付け

10-4. 1 週間ほどで認証エラーになる
Failed to ... : couldn't fetch token: invalid_grant
OAuth 同意画面が「外部」かつ「テスト」状態のため、トークンが 7 日で失効しています。

恒久対策：OAuth 同意画面で アプリを公開 する（3-3 参照）

一時対策：次のコマンドで再認証する

rclone config reconnect gdrive:
10-5. 403 rateLimitExceeded / userRateLimitExceeded が出る
独自のクライアント ID を使う（手順 3）
同時転送数を減らす：--transfers 2 --checkers 4
転送レートを制限する：--tpslimit 10
10-6. 1 日のアップロード上限
Google Drive には、1 アカウントあたり 1 日 750 GB のアップロード上限があります。 上限に達した場合は、翌日まで待つか、--drive-stop-on-upload-limit を付けて処理を止めてください。

10-7. 詳細なログを確認したい
rclone lsd gdrive: -vv
-vv を付けると DEBUG レベルのログが表示されます。

警告

DEBUG ログには機密情報が含まれる場合があります。ログを共有する前に内容を確認してください。

11. 参考リンク
rclone 公式サイト
rclone ダウンロード
rclone Google Drive 設定ガイド（英語）
独自クライアント ID の作成方法（英語）
rclone コマンド一覧（英語）
Google Cloud Console
