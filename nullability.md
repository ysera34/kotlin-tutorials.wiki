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

4. notnull guarantee (!!)
```KOTLIN
val str1 : String? = "hello"

val str2 : String = str1 // Error
val str3 : String? = str1 // OK

val str4 : String = str1!! // OK
```

5. safety call (?.)
```KOTLIN
val str : String? = null

var upperCase = if (str != null) str else null // null
upperCase str?.toUpperCase // null
```

6. elvis (?:)
```KOTLIN
val str : String? = null

var upperCase = if (str != null) str else null // null
upperCase str?.toUpperCase ?: "do init" // do init
```