- 参考記事：[Node.jsとExpressとMySQLの簡単サンプル](https://qiita.com/tiwu_official/items/9ffc8e1fd1173b1a9e40)
# MySQLの値をExpressを使って取得する
1. プロジェクト作成
```coffee
yarn init -y
yarn add mysql express
```
2. mysqlを起動
```coffee
mysql -u root -p
# root #
```
3. DBにデータ作成
```coffee
CREATE DATABASE NodeTest;
USE NodeTest;
CREATE TABLE test_table(id int(11), name varchar(255));
INSERT INTO test_table VALUES(1, 'testname');
```
- 中身
```
mysql> SELECT * FROM test_table;
+------+----------+
| id   | name     |
+------+----------+
|    1 | testname |
+------+----------+
1 row in set (0.00 sec)
```
4. プロジェクトに `./index.js` を追加
```js
const express = require('express');
const app = express();
const mysql = require('mysql');

const connection = mysql.createConnection({
  host: 'localhost',
  user: 'root',
  password: 'root',
  database: 'NodeTest'
});

app.listen(3000, () => {
  console.log('Example app listening on port 3000!');
});

app.get('/', (request, response) => {
  connection.query('SELECT * FROM test_table', function (error, results, fields) {
    if (error) throw error;
    response.send(results[0]);
  });
});
```
5. 実行
```coffee
node ./
```
- 結果
```json
{"id":1,"name":"testname"}
```