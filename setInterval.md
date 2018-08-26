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