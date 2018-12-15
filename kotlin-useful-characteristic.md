1. 확장함수 : 원래 있던 클래스에 기능을 추가하는 함수
2. 형변환 : 숫자형 자료형끼리 쉽게 형변환 가능
3. 형 체크 : 변수의 형이 무엇인지 검사하는 기능
4. 고차 함수 : 인자로 함수를 전달하는 기능
5. 동반 객체 : 클래스의 인스턴스 생성 없이 사용할 수 있는 객체
6. let() 함수 : 블록에 자기 자신을 전달하고 **수행된 결과를 반환**하는 함수
7. apply() 함수 : 블록에 자기 자신을 전달하고 **이 객체를 반환**하는 함수
8. with() 함수 : 인자로 객체를 받고 블록에서 수행된 결과를 반환하는 함수
9. run() 함수 : 익명함수처럼 사용하거나, 블록에 자기 자신을 전달하고 수행된 결과를 반환하는 함수

***

1. 확장함수
* 쉽게 기존 클래스에 함수를 추가
* 확장 함수를 추가할 클래스에 점을 찍고 함수 이름을 작성
* 확장 함수 내부에서는 이 객체를 `this`로 접근 (이러한 객체를 리시버 객체라고함)
* 상속이 안되는 `final class` 도 가능
```KOTLIN
fun Int.isEven() = this % 2 == 0

val a = 5
val b = 6

println(a.isEven()) // false
println(b.isEven()) // true
```

2. 형변환
* 숫자형 자료형끼리는 `to자료형()` 메서드를 사용하여 형변환이 가능
```KOTLIN
val a = 10L
val b = 20

val c = a.toInt() // Long to Int
val d = b.toDouble() // Int to Double
val e = a.toString() // Long to String
```

* 숫자 형태의 문자열을 숫자로 바꿀 때는 자바와 마찬가지로 `Integer.parseInt()` 메서드를 사용
```KOTLIN
val intStr = "10"
val str = Integer.parseInt(intStr)
```

* 일반 클래스 간에 형변환을 하려면 `as` 키워드를 사용
```KOTLIN
open class Animal

class Dog: Animal()

val dog = Dog()

val animal = dog as Animal // dog to Animal
```

3. 형 체크
* `is` 키워드를 사용하여 형을 체크할 수 있음. (자바의 `instanceOf`에 대응)
```KOTLIN
val str = "hello"

if (str is String) {
    println(str.toUpperCase())
}
```

4. 고차함수
* 함수의 인수로 함수를 전달하거나 함수를 반환할 수 있음.
* **higher-order function** _고계 함수_
```KOTLIN
// 인수: 숫자, 숫자, 하나의 숫자를 인수로 하는 반환값이 없는 함수
fun add(x: Int, y: Int, callback: (sum: Int) -> Unit) {
    callback(x + y)
}
// 함수는 { }로 감싸고 내부에서는 반환값을 it로 접근할 수 있음
add(5, 3, { println(it) }) // 8
```

5. 동반객체
* 자바의 `static`과 같은 정적인 메서드를 만들 수 있는 키워드를 제공하지 않음.
* 대신 동반 객체(`companion object`)로 이를 구현
```KOTLIN
class Fragment {
    companion object {
        fun newInstance(): Fragment {
            println("created")
        }
    }
}

val fragment = Fragment.newInstance()
```
> 팩터리 메서드
> 1. 생성자가 아닌 메서드를 사용해 객체를 생성하는 코딩 패턴
> 2. 클래스와 별개로 보며 포함 관계도 아님
