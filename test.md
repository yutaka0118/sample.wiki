package test

import com.sun.javaws.exceptions.InvalidArgumentException
import spock.lang.Specification;
public class TestUnitSpec extends Specification {

    def test() {

        setup:
        def bean = Mock(SomeBean)
        SomeBean bean2 = Mock()

        when:
        def result = bean.methodOfSomeBean("abb")
        println result

        def result2 = bean2.methodOfSomeBean("abc")
        println result2

        then:
//        1 * bean./m.*n/() >> 123 >> 123
//        2 * _.methodOfSomeBean(_) >>> [123,456]
//        (1..3) * bean.methodOfSomeBean() >> 123
//        1 * _.methodOfSomeBean() >> 123
//        1 * bean.methodOfSomeBean(_) >> {String string -> string.size() > 2 ? 123 : 456}

//        bean.methodOfSomeBean(_) >> {String string ->
//            println string
//            throw new InvalidArgumentException()}

        result == 123
    }
}
