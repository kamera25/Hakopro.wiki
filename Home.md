卒業研究のシステムについてまとめるWiki

![スクリーンショット](http://file.religion.indiesj.com/91996ea8.png)

### 資料
* [IEEE広島若手発表会で発表した論文](https://www.dropbox.com/s/6gkmzl1qxy6t3v1/IEEE_SMC_Hiroshima_2014_kamera25.pdf?dl=0)
* [動作説明動画(Youtube)](https://www.youtube.com/watch?v=OXgSqdKiDwA&feature=youtu.be)

### 命令一覧
* NONE - なにもしない(noneboxの指定時に利用)
* FLAGBLUE/FLAGGREEN - フラグ、Gotoの時に使う
* SWAPFIRST - 代入されたエレメントの0番目と1番目を交換
* SWAPEND - 代入されたエレメントの、「一番後ろ」と「後ろから二番目」を交換
* GOTOGREEN - 要素を FLAGGREEN に飛ばす。FLAGGREEN が存在しなければ、真上に飛ばす。
* SWAPMIDDLE - 代入されたエレメントの、「真ん中(要素数/2)」と「真ん中の一つ後ろ(要素数/2-1)」を交換
* PRINT - 代入された要素を 吹き出し に表示。
* STACK - スタック。代入された要素を逆順で返す。
* ADD/SUB/MUL/DIV - 加減乗除。即時実行。
* GOTOBLUE - 要素を FLAGBLUE に飛ばす。FLAGBLUE が存在しなければ、真上に飛ばす。
* SWAPARRAY(index1, index2) - 前から、index1 と index2 の位置にあるカードを交換する。
* SUBSTITUTE(*card) - 変数 card に要素を代入する。即時実行。
* COUNTER(*card) - 変数 card の複製を作り、複製カードを上に飛ばす。
* MINIMUMINDEX( startindex) - startindex より後ろの要素で、もっとも小さい要素を上に打ち上げる。
* PRINT_LN - PRINTとほぼ同一。異なるのは毎要素ごとに後ろにスペースがつく。
* PRINT_LN_VAR - PRINT_LNとほぼ同一。変数のPRINTを行う。
* BLACKHOLE - 代入された要素を削除する。

### 関連しそうなもの
* [Quartz Composer](http://ja.wikipedia.org/wiki/Quartz_Composer) 