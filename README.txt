TESTLIA 接続版スターター

【含まれるもの】
- index.html：Supabase接続済みのログイン・新規登録・ログアウト画面
- supabase/schema.sql：プロフィールテーブルとRLS設定
- この版は認証の土台です。テスト配信・採点・受験履歴・偏差値・管理画面はまだ未実装です。

【必ず先に行うこと】
1. Supabase Dashboard > SQL Editor を開く
2. supabase/schema.sql の中身を貼り付けて Run
3. 実行が成功したら index.html をGitHubリポジトリの既存index.htmlと置き換えてコミット
4. GitHub Pagesで公開したサイトを開いて、新規会員登録を試す

【安全性】
- HTMLに設定しているのはSupabaseの公開可能キー（sb_publishable_）です。
- sb_secret_ や service_role キーはHTML/GitHubに絶対に入れないでください。
- profilesテーブルはRLSを有効にし、本人のプロフィールだけ読み取り可能です。
- 管理者権限はユーザー登録時に自動で付与されません。
- 実運用前にメール認証、パスワードリセット、管理者権限管理、追加テーブルのRLSを整備してください。

【URL】
https://zhtfewegrbyqqnwjgfwm.supabase.co
