## type check is, type casting as
* in java : instanceOf
* in Kotlin : is

* in java : type
* in Kotlin : as

## null safety
* `var a:String = "abc"` `a = null` ❌ _Null can not be a value of non-null type String_
* `var a:String? = "abc"` `a = null` ⭕️

## elvis ?:
* `val len:Int? = a?.length` NPE😥
* `var len:Int =a?.length?:0` 😌

## comparison
* `==` value comparison
* `===` reference comparison