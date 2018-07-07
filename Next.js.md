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

# `next/link`で別のページを作る
- htmlでページを作る感覚をそのままjsに置き換えたような感じ
## インポート
```js
import Link from 'next/link'
```
## pages/index.js
```diff
+ import Link from 'next/link'

const Clock = () => (
    <div>The current time is {
        `${new Date()}`
    }.</div>
);
export default () => (
+    <div>
        <Clock />
+       <Link href="/page2">
+           <a>Page2</a>
+       </Link>
+    </div>
);
```
## pages/page2.js
```jsx
import Link from 'next/link'
export default () => (
    <div>
        <Link href="/">
            <a>Back</a>
        </Link>
    </div>
);
```