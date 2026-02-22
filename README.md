# gongon-app-legal

このリポジトリは、各アプリ向けの法的ページを GitHub Pages で公開するための雛形です。

## GitHub Pages の公開手順
1. GitHub のリポジトリ画面から `Settings > Pages` に移動します。
2. ブランチに `main` を、フォルダーに `/(root)` を選択し、設定を保存します。
3. `https://<ユーザー名>.github.io/gongon-app-legal/` のような URL で公開されます。

## アプリを追加するには
1. `/apps/<アプリケーションID>/index.html` を作成し、そのアプリ固有の法的ページを記述します。
2. 必要に応じて `_shared/style.css` へのスタイルを活用します。
3. ルート `index.html` にアプリ名とディレクトリへのリンクを追加してください。
