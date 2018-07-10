# Firebase
- [公式リファレンス](https://firebase.google.com/docs/web/setup?authuser=0)
## インストール
```coffee
yarn add firebase
```
### 開発用ツールのグローバルインストール
```coffee
npm i -g firebase-tools
```
## 開発用ツールのコマンド
```coffee
firebase login
# カレントディレクトリのプロジェクトとの紐付け
firebase init
```
## 導入
```js
import * as firebase from "firebase";
```
## イニシャライズ
```js
firebase.initializeApp({
  apiKey: "<API_KEY>",
  authDomain: "<PROJECT_ID>.firebaseapp.com",
  databaseURL: "https://<DATABASE_NAME>.firebaseio.com",
  storageBucket: "<BUCKET>.appspot.com",
});
```
## 機能と各公式リファレンス
- [`firebase.auth()`](https://firebase.google.com/docs/auth/?authuser=0)
- [`firebase.storage()`](https://firebase.google.com/docs/storage/?authuser=0)
- [`firebase.database()`](https://firebase.google.com/docs/database/?authuser=0)
- [`firebase.firestore()`](https://firebase.google.com/docs/firestore/?authuser=0)
- [`firebase.messaging()`](https://firebase.google.com/docs/cloud-messaging/?authuser=0)
- [`firebase.functions()`](https://firebase.google.com/docs/functions/?authuser=0)

# 
## グローバルインストール
## 導入
```coffee
# Generate a firebase.json (REQUIRED)
firebase init
# Start development server
firebase serve
```