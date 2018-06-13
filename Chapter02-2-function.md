## declaration
### fun name (name: type, ...) : return type
1. fun add(x:Int, y:Int):Int { return x + y }
2. fun add(x:Int, y:Int):Int = x + y
3. fun add(x:Int, y:Int) = x + y

## default value
fun add(x:Int, y:Int = 10) = x + y

## feature
1. not allow auto casting
2. not allow to cast from int to char
3. use or, and
4. type inference, auto declaration

## vararg
var + arg ...