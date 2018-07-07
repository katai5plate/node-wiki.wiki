# インストール
```bat
yarn -D add babel-cli
```
# 使い方
```bat
npx babel <FILE/DIR>

:[-d/--out-dir] ディレクトリごとにコンパイル
npx babel <BEFORE_DIR> -d <AFTER_DIR>
npx babel <BEFORE_DIR> --out-dir <AFTER_DIR>

:[-o/--out-file] 単一ファイルの出力を分ける
npx babel <BEFORE_FILE> -o <AFTER_FILE>
npx babel <BEFORE_FILE> --out-file <AFTER_FILE>

:[-w/--watch] ファイルを監視して自動コンパイル
npx babel <BEFORE_FILE> -w -o <AFTER_FILE>
npx babel <BEFORE_FILE> --watch -o <AFTER_FILE>
```