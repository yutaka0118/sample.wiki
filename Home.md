Welcome to the sample wiki!

Groovy（グルービー）は、Javaプラットフォーム上で動作する動的プログラミング言語である。

簡易的な言語記述方法

package test

import spock.lang.Specification
import spock.lang.Unroll

class MathSpec extends Specification {

    def "maximum of two numbers"() {
        expect:  //実行してチェックを1行で書くとき
        Math.max(1, 3) == 3
        Math.max(7, 4) == 7
        Math.max(0, 0) == 0
    }

    def "maximum of two numbers_データテーブル"() {
        expect:
        Math.max(a, b) == c

        where:
        a | b || c  //データ変数
        1 | 3 || 3  //データ行
        7 | 4 || 4
        0 | 0 || 0
    }

    def "maximum of two numbers_データパイプ"() {
        expect:
        Math.max(a, b) == c

        where:
        a << [3, 7, 0]
        b << [5, 0, 0]
        c << [5, 7, 0]
    }
}