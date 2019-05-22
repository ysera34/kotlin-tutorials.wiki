## 1. basis
```KOTLIN
fun add(x: Int, y: Int): Int {
    return x + y
}
```

* 반납 자료형을 생략, 블록 {}과 return을 생략
```KOTLIN
fun add(x: Int, y: Int) = x + y
val add = fun(x: Int, y: Int) = x + y
```

* 람다식을 변수에 저장할 수 있고, 이 변수는 일반 함수처럼 사용
```KOTLIN
// { arg1: type1, arg2: type2 -> expression }
var add = { x: Int, y: Int -> x + y }
```

***

## 2. SAM (Single Abstract Method)

* 추상 메서드 하나를 인수로 사용할 때는 함수를 인수로 전달하면 편함.
* 자바로 작성된 메서드가 하나인 인터페이스를 구현할 때는 대신 함수를 작성할 수 있음. (SAM)
```KOTLIN
button.setOnClickListener(object: View.OnClickListener {
    override fun onClick(v: View?) {
        // click
    }
})
```

* 구현하는 인터페이스에 구현해야 할 메서드가 하나뿐일 때는 람다식으로 변경 가능
* 람다식으로 변경되어 코드가 줄었지만 괄호도 중첩되어 있어 기호도 많고 복잡해 보임.
```KOTLIN
button.setOnClickListener({ v: View? ->
    // click
})
```

* 메서드 호출 시 맨 뒤에 전달되는 인수가 람다식인 경우에는 람다식을 괄호 밖으로 뺄 수 있음.
```KOTLIN
button.setOnClickListener() { v: View? ->
    // click
}
```

* 람다가 어떤 메서드의 유일한 인수인 경우에는 메서드의 괄호를 생략 가능
```KOTLIN
button.setOnClickListener { v: View? ->
    // click
}
```

* 컴파일러가 자료형 추론이 가능하면 자료형을 생략 가능
```KOTLIN
button.setOnClickListener { v ->
    // click
}
```

* 인수 `v` 를 사용하지 않는 다면 `_` 대치.
* 인수가 많은 경우에 꼭 사용하는 인수 이외에는 `_` 기호로 변경하여 잘못 사용하는 것을 방지
* 함수형 언어의 특징
```KOTLIN
button.setOnClickListener { _ ->
    // click
}
```

* 람다식에서 인수가 하나인 경우에는 이를 아예 생략
* 블록 내에서 인수를 `it` 로 접근
```KOTLIN
button.setOnClickListener {
    // click
    // it == v
}
```

***
