# インストール
```coffee
yarn add eslint
```
## .eslintrcの生成
- 生成と同時に必要なモジュールが自動DLされる
```coffee
npx eslint --init
```
## VSCODE側の設定
1. [ESLintの拡張機能](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)をインストールしてエディタを開き直す
2. ユーザー設定を開いて`eslint.autoFixOnSave`を`true`にすれば、今後保存時に`eslint --fix`される

# 使い方
- [コマンドの日本語リファレンス](https://code.i-harness.com/ja/docs/eslint/user-guide/command-line-interface)
```coffee
npx eslint <OPTION> <FILE/DIR>
```
- 次のようにすると単に複数選択になる
```coffee
npx eslint <OPTION> <FILE/DIR> <FILE/DIR>
npx eslint <OPTION> <FILE/DIR> <FILE/DIR> <FILE/DIR>
```
## `--fix` できるだけ多くの問題を自動解決する
```coffee
npx eslint --fix <FILE/DIR>
```


