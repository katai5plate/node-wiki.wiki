# グローバルインストール
```coffee
# win
cinst hugo -y
# mac
brew install hugo
```
# プロジェクト新規作成
```coffee
hugo new site <PROJECT_NAME>
```
# チュートリアル
1. サンプルプロジェクト構築
```coffee
cd <PROJECT_NAME>
git init
git submodule add https://github.com/budparr/gohugo-theme-ananke.git themes/ananke
```
2. `content/posts`にサンプル記事を追加
```coffee
hugo new posts/my-first-post.md
```
3. `config.toml`にテーマを追記
```diff
  baseURL = "http://example.org/"
  languageCode = "en-us"
  title = "My New Hugo Site"
+ theme = "ananke"
```
4. サーバー起動 http://localhost:1313/
```coffee
hugo server -D
```
- もしなにも表示されない場合はサーバー再起動