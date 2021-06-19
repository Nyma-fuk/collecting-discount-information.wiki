このレポジトリの目的

みんなのおうちの近くのお店から安売り情報をスクレイピングすることで、みんなが幸せに生きる!

使う言語など
* フロントエンド： **angular** 
 node.js, vue.js, react, etc......
* バックエンド： **Django Python** 

　- 候補: PHP、GO★有力候補、Python、Ruby，
* データベース：

　- 候補：mysql, sqlite3,csv
などなどなど

↓git hubの使い方
-----------------------
git clone https://github.com/Nyma-fuk/collecting-discount-information.git

リモート含めたブランチの確認
 - git branch -a

今いるブランチから作業ブランチを作成する

 - git checkout -b <feature/どういう機能，修正をしたかをかく>

単純なブランチの切り替え

 - git checkout <ブランチ名>



ーーーーーーーーーーーーーーー

プログラムを作成，修正してpushするまでの流れ
 -u ってのは，自分が修正を加えたファイルだけを指定するオプション
 - git add -u

git commit -m "何をしたかをコミットメッセージに書く"
もしくは以下コマンドをたたくと，テキストエディタ（大体vim)が開くので，そこでコミットメッセージを書く
 - git commit 
リモートブランチに送信する作業内容を反映させる
 - git push


参考
Gitの基本的な使い方メモ
https://qiita.com/opengl-8080/items/451c5967cbbc262f4f0d