## 1. basis
```KOTLIN
fun add(x: Int, y: Int): Int {
    return x + y
}
```
```KOTLIN
fun add(x:Int, y: Int) = x + y
```
```KOTLIN
// { arg1: type1, arg2: type2 -> expression }
var add = { x: Int, y: Int -> x + y }
```

## 2. SAM (Single Abstract Method)
```KOTLIN
button.setOnClickListener(object: View.OnClickListener {
    override fun onClick(v: View?) {
        // click
    }
}
```
```KOTLIN
button.setOnClickListener({ v: View? ->
    // click
})
```
```KOTLIN
button.setOnClickListener() { v: View? ->
    // click
}
```
```KOTLIN
button.setOnClickListener { v: View? ->
    // click
}
```
```KOTLIN
button.setOnClickListener { v ->
    // click
}
```
```KOTLIN
button.setOnClickListener { _ ->
    // click
}
```
```KOTLIN
button.setOnClickListener {
    // click
    // it == v
}
```