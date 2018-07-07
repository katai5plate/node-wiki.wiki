# 書き換える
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

# ピクチャリストを配列で取得
```js
var fs = require("fs");
var dir = document.URL.replace("file:///","").split("index.html")[0]+"img/pictures/";
//取得
var ls = fs.readdirSync(dir);
```
## 全ピクチャを一括ローディング
```js
var fs = require("fs");
var dir = document.URL.replace("file:///","").split("index.html")[0]+"img/pictures/";
//取得
var ls = fs.readdirSync(dir);
//処理
ls.forEach(function(v){
  var f = v.split(".")[0];
  ImageManager.loadPicture(f);
  Game_Interpreter.prototype.setWaitMode("image");
  console.log("ロード:\t"+f);
});
```
## 全ピクチャを任意のコモンイベントに羅列
不要素材の自動選別でスクリプトから使ったピクチャが除外されるのを避ける
```js
var fs = require("fs");
var dir = document.URL.replace("file:///","").split("index.html")[0];
var pdir = dir+"img/pictures/";
var cjsn = dir+"data/CommonEvents.json";
//挿入するコモンイベントID
var common_id = 1;
//ピクチャリストの取得
var ls = fs.readdirSync(pdir);
//コモンイベントJSONの取得
var data = JSON.parse(fs.readFileSync(cjsn,"utf8"));
//指定のコモンイベントIDの頭からコマンドを流し込む
var add = ls.map(function(v){return {
  code: 231,
  indent: 0,
  parameters: [1,v,0,0,0,0,100,100,0,0],
}});
data[common_id].list = add.concat(data[common_id].list);
//書き込み
fs.writeFileSync(cjsn,JSON.stringify(data));
//一応
alert(
  "書き換えたJSONをツクール本体と反映させるため、\n"+
  "このままツクールを再起動してください。\n"+
  "また、プロジェクトを保存すると変更がキャンセルされます。"
);
window.close();
```
