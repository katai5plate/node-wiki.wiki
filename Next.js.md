# チュートリアル
1. インストール
```coffee
yarn add next react react-dom
```
2. `package.json`に追記
```json
{
  "main": "pages/index.js",
  "scripts": {
    "dev": "next",
    "build": "next build",
    "start": "next start"
  }
}
```
3. `./pages/index.js`を作成
```jsx
export default () => <div>Welcome to next.js!</div>
```
4. 実行
```coffee
yarn dev
# OR #
yarn run dev
```