# 忘れがちな基礎中の基礎
- コンポーネント名のイニシャルは必ず**大文字**
# jsxの基本
```js
import React from "react";
import ReactDOM from "react-dom";
//import "./index.css";

//コンポーネント（タグ）名
class ShoppingList
//コンポーネントを作るためのもの
extends React.Component
{
    //「ひとくくり」のコンポーネントを返す
    render(){
        //返すコードは()の中で、{}を使ってjsコードを埋め込む
        return(
            <div className="shopping-list">
                <h1>Shopping List for {this.props.name}</h1>
                <ul>
                    <li>Instagram</li>
                    <li>WhatsApp</li>
                    <li>Oculus</li>
                </ul>
            </div>
        );
        /*
        これと同様：
        return 
            React.createElement("div",{className:"shopping-list"}),
            React.createElement("h1", blah blah blah... ),
            React.createElement("ul", blah blah blah... ),
        */
    }
}

//ここで実際にDOMとして描画する
ReactDOM.render(
    <ShoppingList name="hello!" />,
    document.getElementById('root')
);
```

# コンストラクタとState
```js
class Square extends React.Component {
    //コンストラクタ（初期）
    constructor() {
        //オブジェクトの親関数を呼び出す（ES6。callのようなもの）
        super();
        //状態パラメータ
        this.state = {
            value: null,
        };
    }
    render() {
        //this.setStateでstateを変更
        return (
            <button
                className="square"
                onClick={() => this.setState({value:"X"})}
            >
            {/*ボタンの内容*/}
            {this.state.value}
            </button>
        );
    }
}
```

# 関数でコンポーネントを書く
propは親のこと
```js
class Square extends React.Component {
    render() {
        //this.setStateでstateを変更、propsは親(Board)のこと
        return (
            <button
                className="square"
                onClick={() => this.props.onClick()}
            >
            {/*ボタンの内容*/}
            {this.props.value}
            </button>
        );
    }
}
```
と
```js
function Square(props){
    return (
        <button
                className="square"
                onClick={() => props.onClick()}
        >
            {/*ボタンの内容*/}
            {props.value}
        </button>
    );
}
```
は同じように動く。

# ライフサイクル
- これらはcomponentWillmount(){...}というように使う。
- UnityのAwake、Start、Updateみたいなもの
## componentWillmount
ReactDOM.render()が呼び出される前に１度呼ばれる
## componentDidMount
ReactDOM.render()が呼び出された後に１度呼ばれる
## componentWillUnmount
コンポーネントをDOMから剥がした直後に呼ばれる
## componentWillReceiveProps
コンポーネントのpropsが変化した時に呼ばれる
## componentWillUpdate
コンポーネントが更新される直前に呼ばれる
## componentDidUpdate
コンポーネントが更新された直後に呼ばれる
## shouldComponentUpdate
コンポーネントを更新していいかどうかの制御方法をreturn true/falseで決める