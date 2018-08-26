# 忘れちゃいけないこと
- コンポーネント名のイニシャルは必ず**大文字**
- stateは内部スイッチのようなもの。変更されると再レンダリングする。
- 親がstateを管理していて、子がpropsとして使う
- `const arr = [</>,</>,</>]`というような配列は`{arr}`でレンダリングできる

# 書き方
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
## ボタンをクリックして数字を増やすゲーム
```
[PUSH ME!]

Number of chocolate: 0
```
### まずボタンクリックで数字を増やす
- components/ChocoCounter.js
```jsx
export default props => (
    <div>
        <h1>Number of chocolate: {props.value}</h1>
    </div>
)
```
- components/Game.js
```jsx
import React from 'react';
import ChocoCounter from '../ChocoCounter';
export default class Parent extends React.Component {
    constructor() {
        super();
        this.state = {
            value: 0
        }
    }
    plusOne() {
        this.setState({ value: this.state.value + 1 });
    }
    render() {
        return (
            <div>
                <button onClick={() => this.plusOne()}>PUSH ME!</button>
                <ChocoCounter value={this.state.value} />
            </div>
        );
    }
}
```
- index.js
```jsx
import React from 'react';
import Game from './components/Game';
export default () => (
    <Game />
);
```
### 1秒毎に1つ増やすタイマー処理を作る
- components/Game.js
```jsx
import React from 'react';
import ChocoCounter from '../ChocoCounter';
export default class Parent extends React.Component {
    constructor() {
        super();
        this.state = {
            value: 0
        }
    }
    plusOne() {
        this.setState({ value: this.state.value + 1 });
    }
    componentWillUnmount() {
        clearInterval(this.timer);
    }
    componentDidMount() {
        this.timer = setInterval(() => this.plusOne(), 1000);
    }
    render() {
        return (
            <div>
                <button onClick={() => this.plusOne()}>PUSH ME!</button>
                <ChocoCounter value={this.state.value} />
            </div>
        );
    }
}
```

# トラブルシューティング
## 'fs'がみつからない
- Reactはブラウザで見るView部分を担当するものなので、fsは使えない。
## setIntervalやonイベントなどで関数がうまく参照されない
- 例えば `setInterval(this.hoge, 1000)` としている場合は、<br>`setInterval(() => this.hoge(), 1000)`としてみる。
## `Element type is invalid: expected a string`...
### 全文
1. `Uncaught Error: Invariant Violation: Element type is invalid: expected a string (for built-in components) or a class/function (for composite components) but got: object.`
### 解法
- `import Hoge from ''`にしないといけないものを`import {Hoge} from ''`にしてない？
## `Warning: Each child in an array`...
### 全文
1. `Warning: setState(...): Cannot update during an existing state transition (such as within "render"). Render methods should be a pure function of props and state.`
2. `Warning: Each child in an array or iterator should have a unique "key" prop. Check the render method of "ListView". See https://fb.me/react-warning-keys for more information.`
### 解法
- render内でループ処理している時
  - `<Hoge key={index}>`のように、コンポーネントに`key`プロパティをつけて、重複しないようにする。
## 'key'に関するエラー
- ループなどで同じタグやコンポーネントをつくったとき、再レンダリングするときに必要になる。
- なんでもいいので、そのループ間で唯一無二の文字列を入れる。最悪ランダムでいい。