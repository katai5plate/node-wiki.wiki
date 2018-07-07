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