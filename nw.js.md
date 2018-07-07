# クリップボード操作
```js
var gui = require("nw.gui");
//取得
gui.Clipboard.get().get("text")
//代入
gui.Clipboard.get().set("Hello!","text");
```

# スクリーンショット取得
```js
const nwgui = require('nw.gui');
const fs = require('fs');
nwgui
  .Window
  .get()
  .capturePage(
    (buf) => {
      fs.writeFile(
        'FILENAME.png', buf, (e) => {
          if (e) throw e;
          console.log('ScreenShot is saved!');
        }
      );
    },
    { format: 'png', datatype: 'buffer' }
  );
```