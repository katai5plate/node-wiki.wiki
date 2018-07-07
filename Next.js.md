# 基礎中の基礎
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
const Clock = () => (
    <div>The current time is {
        `${new Date()}`
    }.</div>
);
export default () => (
    <Clock />
);
```
4. 実行
```coffee
yarn dev
# OR #
yarn run dev
```
5. [http://localhost:3000/ にアクセス](http://localhost:3000/)

# next/link
## インポート
```js
import Link from 'next/link'
```
## 使用例
```html
<Link href="/profile">
  <a>Profile</a>
</Link>
```