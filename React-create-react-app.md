# 新規作成
- [`create-react-app`が何をやっているのか](https://qiita.com/sprout2000/items/fa65a42e3aec2442bfae)
```coffee
create-react-app <app-name>
cd <app-name>
```
- 必要に応じて(Win)
```coffee
rem rm -f src/*
del /Q /F src\*.*
```

# コマンド
- `yarn start`: サーバー開始
- `yarn build`: プロダクション用に静的ファイルとしてアプリをビルドする
- `yarn test`: テスト開始

# 設定
## package.json
- `eslint`と`jest`はすでに入っている。
```diff
{
  "name": "test-ploject",
  "version": "0.1.0",
  "private": true,
  "dependencies": {
    "react": "^16.3.2",
    "react-dom": "^16.3.2",
    "react-scripts": "1.1.4"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test --env=jsdom",
    "eject": "react-scripts eject",
+   "lint-init":"eslint --init",
+   "lint":"eslint src/*.js src/*.jsx --fix"
  }
}
```
## .eslintrc.yml
```diff
  extends: airbnb
+ env:
+   browser: true
```