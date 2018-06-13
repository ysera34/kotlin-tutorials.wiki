## loop range

**1 < i < 10**
* in Java : `for(int i = 1; i < 10; i++)`
* in Kotlin : `for(i in 2..9)`

**10 < i < 1**
* in Java : `for(int i = 10; i > 1; i--)`
* in Kotlin : `for(i in 2 downTo 9)`

**1 < i < 10   (i + 2)   //3,5,7,9**
* in Java : `for(int i = 3; i < 10; i + 2)`
* in Kotlin : `for(i in 2..9 step 2)`

**11 < i < 1   (i - 2)   //10,8,6,4,2**
* in Java : `for(int i = 10; i > 0; i - 2)`
* in Kotlin : `for(i in 10 downTo 1 step 2)`

**list size**
* in Java : `for(int i = 0; i < data.length; i++)`
* in Kotlin : `for(i in 0..data.size - 1)`

**list iterator**
* in Java : `for(String str : list)`
* in Kotlin : `for(str: String in list)`

***

## when (switch)
* in Java : `case A: /*...*/ break;`
* in Kotlin : `A->{ /*...*/ }`

