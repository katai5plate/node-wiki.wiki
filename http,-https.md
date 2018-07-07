# サーバーを立てる
```js
//HTTPサーバモジュールを読み込み
var http = require('http');

//サーバーを作る
var server = http.createServer(function(req, res) {
    //HTMLを送信
    res.end("Hello JSCafe");
});

//ポート3000を監視
server.listen(3000,
    //起動したらコールバック
    ()=>{
        console.log('Server started, listening on : 3000');
    }
)

/*これでもいい
server.on('listening', function(){
    console.log('Server started, listening on : 3000');
});
*/
```
# ソースを取得
```js
//HTTPモジュールを読み込む
const https = require('https');
//URLを取得
const URL = 'https://github.com/';
//本命
const req = https.request(URL, (res) => {
    //ソースを取得
    res.on('data', (chunk) => {
        console.log(`BODY: ${chunk}`);
    });
    //終わった時
    res.on('end', () => {
        console.log('[END]');
    });
})
//エラー時
req.on('error', (e) => {
  console.error(`REQUEST_ERROR: ${e.message}`);
});
//リクエスト終了
req.end();
```