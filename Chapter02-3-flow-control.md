## loop range

_1 < i < 10_
* in Java : `for(int i = 1; i < 10; i++)`
* in Kotlin : `for(i in 2..9)`

_10 < i < 1_
* in Java : `for(int i = 10; i > 1; i--)`
* in Kotlin : `for(i in 2 downTo 9)`

_3,5,7,9_
* in Java : `for(int i = 3; i < 10; i + 2)`
* in Kotlin : `for(i in 2..9 step 2)`

_10,8,6,4,2_
in Java : for(int i = 10; i > 0; i - 2)
in Kotlin : for(i in 10 downTo 1 step 2)

list size
in Java : for(int i = 0; i < data.length; i++)
in Kotlin : for(i in 0..data.size - 1)

list iterator
in Java : for(String str : list)
in Kotlin : for(str: String in list)

***

## when (switch)
in Java : case A: /*...*/ break;
in Kotlin : A->{ /*...*/ }

