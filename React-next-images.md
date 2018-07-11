# Next.js + Images (next-images)
- 画像パスを使えるようにする
## インストール
```coffee
yarn add next-images
```
## 導入
- `next.config.js` をつくる
```js
const withImages = require('next-images');
module.exports = withImages();
```
- 必要に応じてカスタマイズ
```js
const withImages = require('next-images');
module.exports = withImages({
  webpack(config, options) {
    return config
  }
});
```