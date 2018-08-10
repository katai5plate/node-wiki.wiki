# 構成
- 以下に載ってないものに関しては[リファレンスを参照](http://liberty-technology.biz/PublicItems/npm/package.json.html)
- **太字**は必須項目、<u>下線</u>はよく使う項目。

|ラベル|型|説明|
|-|-|-|
|**name**|STRING|モジュール名。importやrequireで利用される。npmでは重複厳禁|
|**version**|"0.0.0"|バージョン。npmでは重要な項目|
|<u>dependencies</u>|OBJECT|後述。依存するモジュール情報|
|<u>devDependencies</u>|OBJECT|後述。開発時にのみ必要なライブラリで、実行時には不要なモジュール情報|
|<u>main</u>|FILEPATH|require(import)されたとき最初に呼ばれるスクリプトの指定|
|<u>scripts</u>|OBJECT|後述。`npm run <script>`コマンドで実行するコマンドの定義|
|description|STRING|モジュール説明。`npm search`に表示される|
|keywords|STRING[]|`npm search`で使われるタグのようなもの|
|private|BOOL|非公開かどうか|
|repository|OBJECT|後述。ソースコードが管理されている場所|
|author|STRING|作者名。`名前 <メール> (WEBサイト)`様式を使うのが一般的|
|contributors|STRING[]|作者たち。`名前 <メール> (WEBサイト)`様式を使うのが一般的|
|license|STRING|ライセンス情報。`MIT`など。[IDリストはここで確認できる](https://spdx.org/licenses/)|
|bugs|OBJECT|後述。バグの追跡や報告を行うための連絡先|
|homepage|URL/URI|プロジェクトのWEBサイト|
|jest|OBJECT|jestの設定。[公式リファレンスを参照](https://deltice.github.io/jest/docs/ja/configuration.html)|

# dependencies
- 依存するモジュール情報
- バージョン記述は`^0.0.0`規格
- `^`を削除するとinstall時に最新バージョンをインストールしなくなり、固定バージョンをインストールするようになる
```js
{
  "dependencies": {
    "モジュール名": "バージョン",
    "モジュール名": "バージョン",
    "モジュール名": "バージョン"
  }
}
```

# devDependencies
- 開発時にのみ必要なライブラリで、実行時には不要なモジュール情報
- バージョン記述は`^0.0.0`規格
- `^`を削除するとinstall時に最新バージョンをインストールしなくなり、固定バージョンをインストールするようになる
```js
{
  "devDependencies": {
    "モジュール名": "バージョン",
    "モジュール名": "バージョン",
    "モジュール名": "バージョン"
  }
}
```

# scripts
- `npm run <script>`コマンドで実行するコマンドの定義
- 以下のラベルは`run`を省略できる
  - start
  - test
- `dependencies`, `devDependencies`に入っているモジュールは自動的にPATHに入っているので<br>`node_modules/.bin/`みたいなパスを省略できる

# repository
- ソースコードが管理されている場所

|ラベル|型|説明|
|-|-|-|
|type|"git"/"svn"|管理方法|
|url|URL/URI|リポジトリの場所・URL・URI|

# bugs
- バグの追跡や報告を行うための連絡先

|ラベル|型|説明|
|-|-|-|
|url|URL/URI|バグ追跡・報告先。GitHubのissueが一般的|
|email|EMAIL|バグ報告の連絡先|
