# 参考
- http://wolfbash.hateblo.jp/entry/2017/08/25/121711
# ファイル操作
|command|description|
|-|-|
|:w `file-name.*`|上書き保存、`名前をつけて保存`|
|:w! `file-name.*`|強制的に上書き保存`または名前をつけて保存`|
|:q|閉じる|
|:q!|強制的に閉じる|
|:wq `file-name.*`|強制的に、上書き保存`または名前をつけて保存`してから閉じる|
|:wq! `file-name.*`|強制的に、上書き保存`または名前をつけて保存`してから閉じる|
|ZZ|強制的に上書き保存してから閉じる|
|:s/`before`/`after`/`option`|文字列置換。`option`は`g`で一括、`c`で1回毎、`gc`で毎回チェック|
|:s`begin-line`,`end-line`/`before`/`after`/`option`|指定行数間で文字列置換。`option`は`g`で一括、`c`で1回毎、`gc`で毎回チェック|
# 編集
|command|description|
|-|-|
|i|カーソルの位置からインサートモード移行|
|a|カーソルの位置の次の文字からインサートモード移行|
|I (shift + i)|カーソルのある行の最初からインサートモード移行|
|o|カーソルのある行の下に新しい行を追加してそこからインサートモード移行|
|(Esc)|インサートモードからコマンドモードに戻る|
## 編集系
|command|description|
|-|-|
|yy|カーソル行をコピー|
|dd|カーソル行を削除|
|D (shift + d)|カーソルから後ろを削除|
|p|カーソルにペースト|
|P (shift + p)|カーソルの後ろにペースト|
## 検索系
|command|description|
|-|-|
|/`keyword`|検索する|
|(検索後) n|見つかった単語を次にたどる|
|(検索後) N (shift + n)|見つかった単語を前にたどる|
|(検索後) # (shift + 3)|カーソル位置付近の単語を検索|
## 移動系
|command|description|
|-|-|
|h or ctrl + b (backの意)|カーソルを左へ|
|j or ctrl + n (nextの意)|カーソルを下へ|
|k or ctrl + p (prevの意)|カーソルを上へ|
|l or ctrl + f (forwardの意)|カーソルを右へ|
|gg|カーソルをファイルの先頭へ|
|G (shift + g)|カーソルをファイルの末尾へ(1-)|
|`number`G|カーソルを指定行へ|
|`number`k|カーソルを指定行分、上へ|
|`number`j|カーソルを指定行分、下へ|
|0|カーソルを行頭へ|
|$ (shift + 4)|カーソルを行末へ|
|^|カーソルを行の文字の開始位置へ|
|w|カーソルを次の単語へ|
|H (shift + h, highの意)|カーソルを画面の先頭へ|
|M (shift + m, midの意)|カーソルを画面の真ん中へ|
|L (shift + l, lowの意)|カーソルを画面の末尾へ|
|{ (shift + [)|カーソルを上の空行へ|
|} (shift + ])|カーソルを下の空行へ|
## スクロール
|command|description|
|-|-|
|ctrl + y|カーソルをそのままに上へスクロール|
|ctrl + e|カーソルをそのままに下へスクロール|
|zt (topの意)|カーソル行を画面の先頭になるようスクロール|
|zz|カーソル行を画面の真ん中になるようスクロール|
|zb (bottomの意)|カーソル行を画面の末尾になるようスクロール|
## その他
|command|description|
|-|-|
|:set ts=`number`|タブ幅の変更|
|:set tabstop=`number`|タブ幅の変更|