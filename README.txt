TESTLIA 教科・テスト機能アップデート

内容
- 5教科の一覧と各教科5問のサンプルテスト
- 選択式回答、自動採点、正答率、解説
- Supabaseへの受験履歴保存
- マイページで最近の受験履歴を表示

導入手順
1. SupabaseのSQL Editorで supabase/attempts.sql の内容を実行する。
2. GitHubの sabacan0722/TESTLIA リポジトリで、現在の index.html をこのZIP内の index.html に置き換える。
3. 変更をコミットする。
4. https://sabacan0722.github.io/TESTLIA/ を開き直す。必要ならページを再読み込みする。

注意
- ログイン設定・既存のSupabaseプロジェクト情報は維持している。
- この版は各教科5問の動作確認用サンプル問題。正式な試験問題は管理者機能から追加する次段階で対応する。
- attempts.sql は受験履歴の保存に必要。実行前に必ず同梱ファイルの内容を確認できる。
