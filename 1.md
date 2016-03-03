モッキング
テスト/仕様対象のオブジェクトと、相互作用するオブジェクトの間の、インタラクション(相互作用)を宣言すること。

インタラクション
多重度
対象制約
メソッド制約
引数制約

多重度
何回メソッド呼び出しが行われるかを指定する。
固定の数値や範囲を指定可能。

1 * bean.methodOfSomeBean()　//1回
0 * bean.methodOfSomeBean()　//0回
(1..3) * bean.methodOfSomeBean()　//1〜3回
(1.._) * bean.methodOfSomeBean()　//1回以上
(_..3) * bean.methodOfSomeBean()　//3回以下
_ * bean.methodOfSomeBean()　//0回以上


