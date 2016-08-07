## 概要
DungeonScriptAPIはJavaScriptからResouceDungeonsへ処理を簡単に通すためのAPIです。
主にJavaScriptからJavaへの処理を通す処理などの手続きを行ってくれます。

## handle型について

最初に呼び出される関数の第一引数がhandle型の変数が受け渡されます。


## 関数一覧
<table>
<tr><td>関数名</td><td>第一引数</td><td>第二引数</td><td>第三引数</td><td>第四引数</td><td>第五引数</td><td>第六引数</td><td>第七引数</td></tr>
<tr><td>SetBlock</td><td>handle</td><td>x</td><td>y</td><td>z</td><td>block_id</td><td>damage</td><td>applyphysics</td></tr>
</table>
ブロックを配置する為の関数です。

* <code>handle</code> handle型変数を指定します。
* <code>x</code> 配置するx座標を指定します。 配置する場所は相対指定になります。
* <code>y</code> 配置するy座標を指定します。 配置する場所は相対指定になります。
* <code>z</code> 配置するz座標を指定します。 配置する場所は相対指定になります。
* <code>block_id</code> 配置するブロックIDを指定します。指定するIDはminecraft:から始まります。ID一覧は[こちら](http://minecraft-ids.grahamedgecombe.com/)
* <code>damage</code> 配置するブロックIDのダメージ値を指定します。
* <code>applyphysics</code> 配置さいに周囲のブロックに更新をかけるかどうかを指定します。