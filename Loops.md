KotlinJSL supports several loop statements, find them listed below.

## For loops

Three types of `for` loops are supported. You may loop typical `for` based on condition. Collection iteration and object properties iteration are supported as well.

### Conditional For

Conditional `for` requires three Kotlin lambdas. First argument lambda must define the variable and assign it. Second argument is the conditional one. The variable defined in first argument is then provided as a single parameter in second argument lambda. Third lambda is the action, you also receive the variable defined there.

```kotlin
val syntax = js {
    val collection = Const { JsArray.def<JsNumber>() } assign JsArray.value(0.js, 1.js, 2.js, 3.js)
    For ({ Let { JsNumber.def("i") } assign 0 }, { it lt collection.getLength() }, { it.postInc() }) {
        Log(it)
        If (it gt 2) {
            Break
        }
    }
}
println(syntax)

// Output:
// const collection = [0, 1, 2, 3]
// for (let i = 0; i < collection.length; i++) {
//    console.log(i)
//    if (i > 2) {
//        break
//    }
// }
```

### Collection iteration For

For loop for collection iteration receives two arguments, a lambda and a collection. The lambda expects a variable definition.

```kotlin
val syntax = js {
    val collection = Const { JsArray.def<JsNumber>("collection") } assign JsArray.value(0.js, 1.js, 2.js, 3.js)
    For ({ Const { JsNumber.def("number") } }, collection) {
        Log(it)
        If (it eq 5.js) {
            Continue
        }
    }
}
println(syntax)

// Output:
// const collection = [0, 1, 2, 3]
// for (const number of collection) {
//    console.log(number)
//    if (number == 5) {
//        continue
//    }
// }
```

### Object properties iteration For

For statement to iterate over an object properties required an object definition, provided by a lambda, and the actual object to iterate. The object definition is used to define the `key` field.

```kotlin
val obj = Const { JsObject.def("obj") } assign JsObject.syntax("{ a: 5 }")
For ({ Const { JsObject.def("key") } }, obj) {
    Log(obj[it])
}

// Output:
// const obj = { a: 5 }
// for (const key in obj) {
//    console.log(obj[key])
// }
```

## While loops

### While

While loops require a condition, just like in JavaScript.

```kotlin
val counter = Let { JsNumber.def("counter") } assign 0
While(counter lt 5.js) {
    +counter.postInc()
    Log(counter)
}

// Output:
// let counter = 0
// while (counter < 5) {
//    counter++
//    console.log(counter)
// }
```

### Do While

```kotlin
val counter = Let { JsNumber.def("counter") } assign 0
DoWhile(counter lt 5.js) {
    counter.postInc()
    Log(counter)
}

// Output:
let counter = 0
// do {
//    console.log(counter)
// } while (counter < 5)
```

### Collection for-each loop

Inline collection `forEach` function is also supported.

```kotlin
val numbers = Const { JsArray.def<JsNumber>("numbers") } assign JsArray.value(0.js, 1.js, 2.js)
+numbers.forEach(jsLambda(param = JsNumber.def("number")) {
    Log(it)
})

// Output:
// const numbers = [0, 1, 2]
// numbers.forEach((number) => {
//    console.log(number)
// })
```