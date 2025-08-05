### WordPressサイトのクリーンアップ手順書

#### はじめに

この手順書は、マルウェアや不適切なコードによってサイトがGoogle検索から除外された可能性があるWordPressサイトを、安全な環境に移行・クリーンアップするための参考情報です。

**【前提】**
* **元のサイト（A）：** `https://cntsvllc.xsrv.jp/ofurocafe-yusa.com/`
* **検証環境（B）：** `https://koyogr.xbiz.jp/ofurocafe-yusa.com/`
* **ホスティングサービス：** AもBもエックスサーバーを利用しています。
* **CMS：** WordPress
* **作業環境：** macOS（通称「黒い画面」、ターミナルでのコマンド操作が必要です）
* **WP-CLIの利用：** WP-CLIがサーバーにインストールされていることを前提とします。

#### この作業に必要なもの

* **SSHクライアント：** macOS標準のターミナルなど。
* **FTPクライアント：** FileZillaなど、サーバーとファイルのやり取りができるソフト。
* **テキストエディタ：** `wp-config.php`などのファイルを編集できるもの。
* **WP-CLI（WordPress Command Line Interface）：** サーバー上でWordPressの操作を行うためのツール。

#### ステップ1：事前の準備とバックアップ（必須）

* **サイトAの完全なバックアップを取得します。**
    * **Webデータ:** SSHでAのサーバーに接続し、`tar`コマンドで全ファイルを圧縮します。
        ```bash
        # AのサーバーにSSH接続
        ssh username@A_server_host
        # WordPressサイトのルートディレクトリに移動
        cd /path/to/ofurocafe-yusa.com
        # 全ファイルをtar.gz形式で圧縮
        tar zcvf wordpress_backup.tar.gz .
        # 圧縮したファイルをローカルにダウンロード
        exit
        ```
    * **データベース:** `phpMyAdmin`またはWP-CLIでAのデータベースをエクスポートします。
        ```bash
        # WP-CLIでDBをエクスポートするコマンド
        wp db export A_database_backup.sql
        ```

#### ステップ2：サイトAからサイトBへのデータ移行

* **BのサーバーにSSH接続します。**
    ```bash
    # 例: ユーザー名とホスト名を使って接続
    ssh username@koyogr.xbiz.jp
    ```
* **ダウンロードしたデータをBにアップロードします。**
    * ローカルにダウンロードした`wordpress_backup.tar.gz`をBのサーバーにアップロードし、展開します。
        ```bash
        # ローカルからBのサーバーにファイルをアップロード
        scp wordpress_backup.tar.gz username@koyogr.xbiz.jp:/path/to/B_site_directory
        # BのサーバーにSSH接続
        ssh username@koyogr.xbiz.jp
        # サイトディレクトリに移動
        cd /path/to/B_site_directory
        # ファイルを展開
        tar zxvf wordpress_backup.tar.gz
        ```
* **PHPを修正します。**
    * `wp-config.php`ファイルを編集し、Bのデータベース接続情報に書き換えます。
        ```php
        // Bのデータベース名
        define('DB_NAME', 'B_database_name');
        // Bのデータベースユーザー名
        define('DB_USER', 'B_database_user');
        // Bのデータベースパスワード
        define('DB_PASSWORD', 'B_database_password');
        // Bのデータベースホスト
        define('DB_HOST', 'localhost');
        ```
* **AのデータベースをBにインポートします。**
    * SSH接続したターミナルから、MySQLにログインし、SQLファイルをインポートします。
        ```bash
        # MySQLにログイン
        mysql -u B_database_user -p
        # Bのデータベースを選択
        use B_database_name;
        # Aのバックアップファイルをインポート
        source /path/to/A_database_backup.sql;
        # MySQLからログアウト
        exit;
        ```
* **データベースのURL情報を書き換えます。**
    * **【重要】書き換え前にURLの出現回数を確認します。**
        ```sql
        -- httpとhttpsの両方で出現回数を確認
        SELECT count(*) FROM wp_posts WHERE post_content LIKE '%[http://cntsvllc.xsrv.jp/ofurocafe-yusa.com](http://cntsvllc.xsrv.jp/ofurocafe-yusa.com)%';
        SELECT count(*) FROM wp_posts WHERE post_content LIKE '%[https://cntsvllc.xsrv.jp/ofurocafe-yusa.com](https://cntsvllc.xsrv.jp/ofurocafe-yusa.com)%';
        ```
    * **WP-CLIで置換する場合：**
        ```bash
        # httpsからhttpsへの置換
        wp search-replace '[https://cntsvllc.xsrv.jp/ofurocafe-yusa.com](https://cntsvllc.xsrv.jp/ofurocafe-yusa.com)' '[https://koyogr.xbiz.jp/ofurocafe-yusa.com](https://koyogr.xbiz.jp/ofurocafe-yusa.com)' --all-tables
        # httpからhttpsへの置換（※念のため実施）
        wp search-replace '[http://cntsvllc.xsrv.jp/ofurocafe-yusa.com](http://cntsvllc.xsrv.jp/ofurocafe-yusa.com)' '[https://koyogr.xbiz.jp/ofurocafe-yusa.com](https://koyogr.xbiz.jp/ofurocafe-yusa.com)' --all-tables
        ```
* **作業の便宜上、WordPressの管理者のメールアドレスを変更します。**
    * SSH接続したターミナルから、MySQLにログインし、SQL文で直接メールアドレスを書き換えます。
        ```bash
        # MySQLにログイン
        mysql -u B_database_user -p
        # Bのデータベースを選択
        use B_database_name;
        # メールアドレスを新しいものに更新
        UPDATE wp_users SET user_email = '新しいメールアドレス' WHERE user_login = 'iidaatcnt';
        # MySQLからログアウト
        exit;
        ```

#### ステップ3：クリーンアップとテスト

* **WordPressサイトとして動作することを確認します。**
    * BのURLにアクセスし、管理画面にログインできるか確認します。
* **アップデートとクリーンアップ作業を行います。**
    * **WordPressコアファイルの改ざんチェック:** `wp core verify-checksums`を実行し、コアファイルが公式版と一致するか確認します。
    * **不要なテーマ/プラグインの削除:** `wp-content/themes`や`wp-content/plugins`ディレクトリ内で、不要なものを`rm -rf`コマンドで削除します。
    * **不審なユーザーの削除:** `wp user list`で不審なユーザーを確認し、`wp user delete 不審なユーザー名 --reassign=iidaatcnt`で削除します。
    * **不審なコードの検索:** `grep -r "eval(" .`や`grep -r "base64_decode" .`などのコマンドで、ファイル内に不審なコードがないか検索します。
    * **不正なURLの修正:** `sed -i 's|不審なURL|#|g' path/to/file.php`コマンドで、悪意のあるURLを修正します。
* **関係者を含めてテストを行います。**
    * BのURLを共有し、関係者に表示や動作を確認してもらいます。
* **サーチコンソールに登録します。**
    * BのサイトをGoogle Search Consoleに登録し、サイトマップを送信します。
    * URL検査機能で、BのサイトがGoogleにどう評価されるかテストします。

#### ステップ4：本番サイトへの切り替え準備

* **最終確認が完了したら、切り替え準備完了です。**
    * 関係者全員が動作に問題がないことを確認し、Google Search Consoleでも問題がないことが確認できたら、本番環境への切り替え準備が完了したと判断します。
    * 移行スケジュールを立て、本番環境と切り替えます。

---

**【免責事項】**

この手順書は、特定の状況における参考情報として作成されたものです。記載されているコマンドや操作は、お客様の環境や状況によって異なる場合があります。
この手順書を参考に作業を実施される際は、必ずご自身の判断と責任において行ってください。本手順書の内容を忠実に実施された場合でも、予期せぬ問題が発生した場合、当方は一切の責任を負いかねます。