## 実行成功したらタイマーを切る
```js
  componentDidMount() {
    const tryit = () => {
      if (window.PR) {
        console.log("prettyPrint is successful");
        window.PR.prettyPrint();
        clearInterval(timer);
        return true;
      }
      console.log("prettyPrint failed");
      return false;
    }
    const timer = setInterval(tryit, 5000);
    setTimeout(tryit, 1000);
  }
```
## 停止ボタンを押したらストップする
```js
document.getElementById("stop").addEventListener("click", () => {
  doStop = true
});

let doStop = false;
const tryit = () => {
  console.log(
    doStop
  )
  doStop && clearInterval(timer);
}
const timer = setInterval(tryit, 1);
```