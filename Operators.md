### Arithmetical

Arithmetical operators are overloaded in Kotlin so you can use them like you would do in Javascript.

```kotlin
val syntax = js {
    val result = Const { JsNumber.def("result") } assign (5.js - 3.js) * (10.js + 2.js)
    val text = Const { JsString.def("text") } assign "The result is: ".js + result
    Log(text)
}
println(syntax)

// Output:
// const result = (5 + 3) * (10 + 2)
// const text = 'The result is: ' + result
// console.log(text)
```

### Logical

Logical operators can be applied using infix functions to emulate them:

| Javascript operator | Kotlin reference |
|---------------------|------------------|
| &&                  | and              |
| II                  | or               |
| !                   | !                |

```kotlin
val syntax = js {
    val bool0 = Const { JsBoolean.def() } assign true
    val bool1 = Const { JsBoolean.def() } assign false
    val result = Const { JsBoolean.def("result") } assign bool0 and bool1
    Log(result)
}
println(syntax)

// Output:
// const boolean_1 = true
// const boolean_2 = false
// const result = boolean_1 && boolean_2
// console.log(result)
```

### Equality

| Javascript operator | Kotlin reference |
|---------------------|------------------|
| ==                  | eq               |
| != | neq |
| ===                 | seq              |
| !== | nseq |
| !                   | !                |

```kotlin
val syntax = js {
    val result = Const { JsBoolean.def("result") } assign (5.js eq 5.js)
    Log(result)
}
println(syntax)

// Output:
// const result = 5 == 5
// console.log(result)
```

You can use parenthesis to group expressions just like you would do it in Kotlin.

```kotlin
val syntax = js {
    val bool0 = +JsBoolean.def().declare(Const).assignValue(5.js eq 5.js)
    val bool1 = +JsBoolean.def().declare(Const).assignValue(false)
    val bool2 = +JsBoolean.def().declare(Const).assignValue(true)
    +jsLog(bool1 and (bool2 or bool0))
}
println(syntax)

// Output:
// const boolean_4 = 5 == 5
// const boolean_5 = false
// const boolean_6 = true
// console.log(boolean_5 && (boolean_6 || boolean_4))
```