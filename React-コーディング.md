# 忘れちゃいけないこと
- コンポーネント名のイニシャルは必ず**大文字**
- stateは内部スイッチのようなもの。変更されると再レンダリングする。
- 親がstateを管理していて、子がpropsとして使う

# コンポーネント
## HelloWorld
```html
<h1> Hello, World! </h1>
```
### `<HelloWorld />`
- components/HelloWorld/index.js
```jsx
export default props => (
    <div>
        <h1>Hello, World!</h1>
    </div>
)
```
- index.js
```jsx
import React from 'react';
import HelloWorld from './components/HelloWorld';
export default () => (
    <HelloWorld />
);
```
### `<Hello> World </Hello>`
- components/Hello/index.js
```jsx
export default props => (
    <div>
        <h1>Hello, {props.children}!</h1>
    </div>
)
```
- index.js
```jsx
import React from 'react';
import Hello from './components/Hello';
export default () => (
    <Hello>World</Hello>
);
```
### `<Hello target="World" />`
- components/Hello/index.js
```jsx
export default props => (
    <div>
        <h1>Hello, {props.target}!</h1>
    </div>
)
```
- index.js
```jsx
import React from 'react';
import Hello from './components/Hello';
export default () => (
    <Hello target="World" />
);
```

# トラブルシューティング
## setIntervalやonイベントなどで関数がうまく参照されない
- 例えば `setInterval(this.hoge, 1000)` としている場合は、<br>`setInterval(() => this.hoge(), 1000)`としてみる。