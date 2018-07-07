# インストール
```coffee
yarn -D add babel-cli
```
## 主なプリセット
```coffee
yarn -D add babel-preset-env
yarn -D add babel-preset-es2015
yarn -D add babel-preset-react
```
- 各公式リファレンス：
  - [env](https://babeljs.io/docs/en/babel-preset-env), [es2015](https://babeljs.io/docs/en/babel-preset-es2015), [react](https://babeljs.io/docs/en/babel-preset-react),
  - [es2016](https://babeljs.io/docs/en/babel-preset-es2016), [es2017](https://babeljs.io/docs/en/babel-preset-es2017), [latest](https://babeljs.io/docs/en/babel-preset-latest),
  - [stage-0](https://babeljs.io/docs/en/babel-preset-stage-0), [stage-1](https://babeljs.io/docs/en/babel-preset-stage-1), [stage-2](https://babeljs.io/docs/en/babel-preset-stage-2), [stage-3](https://babeljs.io/docs/en/babel-preset-stage-3)
  - [flow](https://babeljs.io/docs/en/babel-preset-flow), [minify](https://babeljs.io/docs/en/babel-preset-minify)

# 使い方
- [公式リファレンス](http://babeljs.io/docs/en/babel-cli/)
```coffee
npx babel <FILE/DIR>
```
## `-d/--out-dir` ディレクトリごとにコンパイル
```coffee
npx babel <BEFORE_DIR> -d <AFTER_DIR>
npx babel <BEFORE_DIR> --out-dir <AFTER_DIR>
```
## `-o/--out-file` 単一ファイルの出力を分ける
```coffee
npx babel <BEFORE_FILE> -o <AFTER_FILE>
npx babel <BEFORE_FILE> --out-file <AFTER_FILE>
```
## `-w/--watch` ファイルを監視して自動コンパイル
```coffee
npx babel <BEFORE_FILE> -w -o <AFTER_FILE>
npx babel <BEFORE_FILE> --watch -o <AFTER_FILE>
```
## `--compact=true` 圧縮出力
```coffee
npx babel <BEFORE_FILE> --compact=true -o <AFTER_FILE>
```

# .babelrc
- これをルートに作成することで設定が可能
- [公式リファレンス](http://babeljs.io/docs/en/babelrc/)
## 単純設定
```js
{
  "presets": ["es2015"]
}
```
## `babel-preset-env`でブラウザ環境を詳細指定
```js
{
  "presets": [
    ["env", {
      "targets": {
        "browsers": ["last 2 versions", "safari >= 7"]
      }
    }]
  ]
}
```

# gulpfile.js
- gulpを使用している場合、ソース内にbabelrcの内容を記述することもできる
```js
const gulp = require('gulp');
const babel = require('gulp-babel');
const babelrc = {
  presets: ['es2015']
};
gulp.task('build', function () {
  gulp.src(['src/*.js'])
    .pipe(babel(babelrc))
    .pipe(gulp.dest('output'));
});
gulp.task('default', ['build']);
```

# babel-polyfill
- 古いブラウザでもある程度動かせるようにする
- [公式リファレンス](http://babeljs.io/docs/en/babel-polyfill)
## インストール
```coffee
yarn -S add babel-polyfill
```
## 使い方
- 最初に呼び出される最上のソースに以下を追記
```js
import "babel-polyfill";
// または
require("babel-polyfill");
```