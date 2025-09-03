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

### Accessing data

Array type is designed like the JavaScript structure, dealing with data is like in JavaScript.

```kotlin
val syntax = js {
    val numbers = Const { JsArray.def<JsNumber>("numbers") } assign JsArray.value(0.js, 1.js, 2.js, 3.js, 4.js)
    val firstElement = Const { JsNumber.def("firstElement") } assign numbers[0]
    Log(firstElement)
}
println(syntax)

// Output:
// const numbers = [0, 1, 2, 3, 4]
// const firstElement = numbers[0]
// console.log(firstElement)
```

### Adding values

Use the `push` function of the array type.

```kotlin
val syntax = js {
    val numbers = Const { JsArray.def<JsNumber>("numbers") } assign JsArray.value(0.js, 1.js, 2.js, 3.js, 4.js)
    +numbers.push(5.js, 6.js)
    Log(numbers)
}
println(syntax)

// Output:
// const numbers = [0, 1, 2, 3, 4]
// numbers.push(5, 6)
// console.log(numbers)
```

### Other functionalities

Array type has the same functions available as in JavaScript. Use autocompletion and methods documentation. If method documentation not available you can check JavaScript documentation as well.