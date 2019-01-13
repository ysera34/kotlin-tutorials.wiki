# 명령어 구성
1. 코틀린 컴파일러로 `jar` 파일 생성 => `Lambda.jar` 생성
```BASH
kotlinc Lambda.kt -include-runtime -d Lambda.jar
``` 
2. `jar`실행
```BASH
java -jar Lambda.jar
```
3. 변환된 `java` `class` 출력
```BASH
javap -p -cp Lambda.jar LambdaKt
```

***

# 코틀린과 자바파일 비교

1. kotlin source code
```KOTLIN
fun main(args: Array<String>) {
    println(sum1(10, 20))

    println(sum2_1(10, 20))
    println(sum2_2(10, 20))

    println(sum3_1(10, 20))
    println(sum3_2(10, 20))
    println(sum3_3(10, 20))
    println(sum3_4(10, 20))

    println(sum4_1(10, 20))
    println(sum4_2(10, 20))

    println(sum5(10, 20))

    println(sum6(10, 20))

    println(sum7_1(10, 20))
    println(sum7_2(10, 20))
}

fun sum1(a: Int, b: Int): Int {
    return a + b
}

fun sum2_1(a: Int, b: Int): Int = a + b
fun sum2_2(a: Int, b: Int) = a + b

// anonymous fun #1 Specify function type
val sum3_1: (Int, Int) -> Int = fun(a: Int, b: Int): Int { return a + b }
val sum3_2: (Int, Int) -> Int = fun(a: Int, b: Int) =  a + b
val sum3_3: (Int, Int) -> Int = fun(a, b): Int { return a + b }
val sum3_4: (Int, Int) -> Int = fun(a, b) = a + b

// anonymous fun #2 Omit function type
val sum4_1 = fun(a: Int, b: Int): Int { return a + b }
val sum4_2 = fun(a: Int, b: Int) = a + b

// lambda #1 Specify function type
val sum5: (Int, Int) -> Int = {a, b -> a + b} // => lambda sum3

// lambda #2 Omit function type
val sum6 = {a: Int, b: Int -> a + b} // => lambda sum4

// If you write multiple expressions in a lambda expression on one line, you must put a semicolon in the middle.
// When there are multiple expressions in a lambda expression, the result of the last expression is the return value.
val sum7_1 = {a: Int, b: Int -> println(a + b); a + b}
val sum7_2 = {a: Int, b: Int -> a + b; println(a + b)}
```

2. `javap -p -cp Lambda.jar LambdaKt` 로 `java class` 출력
```BASH
Compiled from "Lambda.kt"
```
```JAVA
public final class LambdaKt {
  private static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> sum3_1;
  private static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> sum3_2;
  private static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> sum3_3;
  private static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> sum3_4;
  private static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> sum4_1;
  private static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> sum4_2;
  private static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> sum5;
  private static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> sum6;
  private static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> sum7_1;
  private static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, kotlin.Unit> sum7_2;
  public static final void main(java.lang.String[]);
  public static final int sum1(int, int);
  public static final int sum2_1(int, int);
  public static final int sum2_2(int, int);
  public static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> getSum3_1();
  public static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> getSum3_2();
  public static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> getSum3_3();
  public static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> getSum3_4();
  public static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> getSum4_1();
  public static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> getSum4_2();
  public static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> getSum5();
  public static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> getSum6();
  public static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, java.lang.Integer> getSum7_1();
  public static final kotlin.jvm.functions.Function2<java.lang.Integer, java.lang.Integer, kotlin.Unit> getSum7_2();
  static {};
}
```
