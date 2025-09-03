## Array

Array data structure in KotlinJSL is designed to support generics and behave like that.

### Declaration

Declaration of arrays is just like any other data type. 

```kotlin
val code = js {
    val numbers = Const { JsArray.def<JsNumber>("numbers") } assign JsArray.value<JsNumber>(0.js, 1.js, 2.js, 3.js, 4.js)
    Log(numbers)
}
println(code)

// Output:
// const numbers = [0, 1, 2, 3, 4]
// console.log(numbers)
```