# Canvas描画プラグイン雛形
```js
/*:ja
 * @param DRAW ID
 * @desc SceneManager._sceneに関連付けるSpriteのオブジェクト名
 * @default drawer
 */
(() => {
    const [width, height] = [SceneManager._screenWidth, SceneManager._screenHeight];

    // param設定用
    const PLUGIN_NAME = "test";
    // 描画用
    const draw = context => {
        context.fillText("aaa", width - TouchInput._x, 48);
    }

    const drawId = PluginManager.parameters(PLUGIN_NAME)["DRAW ID"];
    const { update } = Game_Screen.prototype;
    Game_Screen.prototype.update = function () {
        update.apply(this);
        main();
    }
    const main = () => {
        if (!SceneManager._scene[drawId]) {
            SceneManager._scene[drawId] = new Sprite();
            SceneManager._scene[drawId].bitmap = new Bitmap(width, height);
            SceneManager._scene.addChild(SceneManager._scene[drawId]);
        }
        const { bitmap } = SceneManager._scene[drawId];
        const { context } = bitmap;
        bitmap.clear();
        // context.textBaseline = 'top'; // テキストの基準位置を左上にする
        draw(context);
    }
})()
```
## これでもよさそう
```js
if (!SceneManager._scene[drawId]) {
    SceneManager._scene[drawId] = new Sprite();
    SceneManager._scene[drawId].bitmap = new Bitmap(width, height);
    SceneManager._scene.addChild(SceneManager._scene[drawId]);
}
```
　↓↓↓
```js
SceneManager._scene[drawId] || SceneManager._scene.addChild(
    SceneManager._scene[drawId] = new Sprite(new Bitmap(width, height))
)
```