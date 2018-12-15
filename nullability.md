1. null permission
```KOTLIN
val a : String // Error
val a : String = null // Error
val a : String? = null // OK
```

2. lateinit (var)
```KOTLIN
lateinit var a : String // OK

a = "hello"
println(a) // hello
```

3. lazy (val)
```KOTLIN
val str : String by lazy {
    println("init")
    "hello"
}

println(str) // init; hello
println(str) // hello
```