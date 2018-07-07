# .travis.yml
- [【TravisCI】travis.ymlに書くあれこれ](https://qiita.com/oh_rusty_nail/items/157241b6cb5a304462fe)

## 主に使う設定
|ラベル|型|説明|
|-|-|-|
|languare|STRING|使用言語。これに基づいて環境が構築される。[公式リファレンスを参照](https://docs.travis-ci.com/user/languages/)
|script|STRING[]|実行するshellコマンド|
- 記述例
```yml
languare: node_js
script:
  - npm install
  - npm start
```