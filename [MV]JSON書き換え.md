# 自分自身を書き換える
書き換え前のデータはツクール側で保持されてて、変更後に保存すると復元してしまう。
```js
var fs = require("fs");
var dir = document.URL.replace("file:///","").split("index.html")[0]+"data/";
var target = dir+"System.json";
//取得
var data = JSON.parse(fs.readFileSync(target,"utf8"));
//書換
data.sounds.forEach(function(v){v.name=""});
//上書
fs.writeFileSync(target,JSON.stringify(data));
//一応
alert(
  "書き換えたJSONをツクール本体と反映させるため、\n"+
  "このままツクールを再起動してください。\n"+
  "また、プロジェクトを保存すると変更がキャンセルされます。"
);
window.close();
```
## BGMと効果音の設定を全部切る
```js
var fs = require("fs");
var dir = document.URL.replace("file:///","").split("index.html")[0]+"data/";
var target = dir+"System.json";
//取得
var data = JSON.parse(fs.readFileSync(target,"utf8"));
//音楽を消していく
var music = [
  ["titleBgm","battleBgm","victoryMe","defeatMe","gameoverMe",],
  ["boat","ship","airship"],
];
music[0].forEach(function(v){data[v].name=""});
music[1].forEach(function(v){data[v].bgm.name=""});
//効果音を一掃
data.sounds.forEach(function(v){v.name=""});
//上書
fs.writeFileSync(target,JSON.stringify(data));
//一応
alert(
  "書き換えたJSONをツクール本体と反映させるため、\n"+
  "このままツクールを再起動してください。\n"+
  "また、プロジェクトを保存すると変更がキャンセルされます。"
);
window.close();
```