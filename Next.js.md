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
- 実はこうでもいい
```jsx
export default () => (
    <div>The current time is {
        `${new Date()}`
    }.</div>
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

# `next-routes`で架空のパスにページを置く
- サーバーの処理を変更して可能にする。
## インストール
```coffee
yarn add next-routes
```
## pages/index.js
```diff
- import Link from 'next/link'
+ import { Link } from '../routes'

const Clock = () => (
    <div>The current time is {
        `${new Date()}`
    }.</div>
);
export default () => (
     <div>
        <Clock />
-       <Link href="/page2">
+       <Link route="page2">
            <a>Page2</a>
        </Link>
     </div>
);
```
## pages/page2.js
```diff
- import Link from 'next/link'
+ import { Link } from '../routes'
export default () => (
    <div>
-       <Link href="/">
+       <Link route="index">
            <a>Back</a>
        </Link>
    </div>
);
```
## ./routes.js
- .add(`ページのファイル名`, `表示したいパス`)
```js
const routes = module.exports = require('next-routes')();
routes
    .add('index', '/THIS/IS/index')
    .add('page2', '/NONEXISTENT/DIRECTORY/please/back')
```
## ./server.js
```js
const next = require('next');
const routes = require('./routes');
const app = next({ dev: process.env.NODE_ENV !== 'production' });
const handler = routes.getRequestHandler(app);
const { createServer } = require('http');

const port = 3000;

app.prepare().then(() => {
    createServer(handler).listen(port);
})
```
## package.json
```diff
"scripts": {
- "dev": "next",
+ "dev": "node server.js",
  "build": "next build",
- "start": "next start"
+ "start": "NODE_ENV=production node server.js"
}
```