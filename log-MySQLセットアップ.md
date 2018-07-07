# WindowsのMySQLセットアップメモ
## インストールからログインまで
1. Chocolateyから `cinst -y mysql` でグローバルインストールし、Cmdを開き直す
2. `mysql -u root` でログイン
- `ERROR 1045`等でうまくいかないときは `net stop mysql && net start mysql` を試してみる
## rootのパスワードを設定
3. 以下を入力する
```coffee
SET PASSWORD FOR root@localhost=PASSWORD('root');
```
4. 次回から以下のコマンドでログインする
```coffee
mysql -u root -p
# ↓ #
root
```
## GUIツール`HeidiSQL`を使う
```coffee
cinst -y heidisql
```
### トラブルシューティング
#### `Incorrect string value`エラーの解決
- 文字コード関連の問題。
- テーブルのオプションの「デフォルトの照合順序」を`utf8_general_ci`に変更。
  - ダメなら`utf8mb4_general_ci`
  - ここで設定しても、稀に一部カラムだけ「整合順序」が違う場合があるため、その場合は空欄にする。