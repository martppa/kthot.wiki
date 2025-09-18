# Async element

Asynchrony in KotlinJSL is designed to be as close as possible to the Javascript experience. Asynchrony is mimicked through the `JsPromise` class which represents the `Promise` API in Javascript. Asynchronous functions or lambdas are callable type that return a `JsPromise`, no matter if you are building a non-returning function or lambda. You can create async functions and lambdas using their respective builders. Just like normal functions and lambdas, you can create up to 5 parameters callable of both kinds.

## Async lambdas

To create any async lambda use the async builders providing the required parameters. To declare the variable to store the lambda, please note the `asyncDef` companion method must be used.

### No returning async lambda with no parameter

```kotlin
val syntax = js {
    val lambda = Const { JsLambda0.asyncDef() } assign jsAsyncLambda {
       Log("Printed from within an async lambda!")
    }
}
println(syntax)

// Output:
// const lambda_3 = async () => {
//    console.log('Printed from within an async lambda!')
// }
```

### Returning async lambda with no parameter

```kotlin
val syntax = js {
    val lambda = Const { JsResultLambda0.asyncDef<JsNumber>() } assign jsAsyncResultLambda {
        Log("Returning a number!")
            Return { JsNumber.value(5) }
        }
    }
}
println(syntax)

// Output:
// const lambda_3 = async () => {
//     console.log('Returning a number!')
//     return 5
// }
```

### Async lambda with parameter

```kotlin
val syntax = js {
    val lambda = Const { JsResultLambda1.asyncDef<JsNumber, JsNumber>() } assign jsAsyncResultLambda(
        JsNumber.def("p1")
    ) {
        Log("Returning a number!")
        Return { it }
    }
}
println(syntax)

// Output:
// const lambda_3 = async (p1) => {
//    console.log('Returning a number!')
//    return p1
// }
```

## Creating async functions

To define functions apply the same principle as for lambda. Except that for functions you don't need to declare a variable. Although it's totally possible.

### Simple async function.

```kotlin
val syntax = js {
    val functionRef = AsyncFunction(name = "printMessage") {
        Log("Printed from inside an async function!")
    }
}
println(syntax)

// Output:
// async function printMessage() {
//     console.log('Printed from inside an async function!')
// }
```

### Definition of parameter async function

```kotlin
val syntax = js {
    val functionRef = AsyncFunction(name = "printMessage", JsString.def("message")) {
        Log(it)
    }
    +functionRef("Printed from inside an async function!".js)
}
println(syntax)

// Output:
// async function printMessage(message) {
//     console.log(message)
// }
// printMessage('Printed from inside an async function!')
```

_**Important:** All async functions and lambdas return a `JsPromise` object. You may call JavaScript promise methods to execute them just like in JavaScript. `JsPromise` methods require a lambda object._

```kotlin
val syntax = js {
    val functionRef = AsyncResultFunction(name = "printMessage", JsString.def("message")) {
        Log(it)
        Return { "Value returned!".js }
    }
    +functionRef("Printed from inside an async function!".js).then(jsLambda(JsString.def("value")) {
        Log(it)
    })
}
println(syntax)

// Output:
// async function printMessage(message) {
//     console.log(message)
//     return 'Value returned!'
// }
// printMessage('Printed from inside an async function!').then((value) => {
//     console.log(value)
// })
```

# Awaiting promises

As described before, all async elements return a `JsPromise`. Promises can be awaited just like in JavaScript.

```kotlin
val syntax = js {
    val functionRef = AsyncResultFunction(name = "printMessage", JsString.def("message")) {
        Log(it)
        Return { "Value returned!".js }
    }
    val result = Const { JsString.def("result") } assign await { functionRef("Printed from inside an async function!".js) }
    Log(result)
}
println(syntax)

// Output:
// async function printMessage(message) {
//     console.log(message)
//     return 'Value returned!'
// }
// const result = await printMessage('Printed from inside an async function!')
// console.log(result)
```

## Catching rejected promises

Rejected promises can be caught by using a try-catch block.

```kotlin
val syntax = js {
    val functionRef = AsyncResultFunction(name = "printMessage", JsString.def("message")) {
        Log(it)
        Throw { JsError.value("Thrown error") }
        Return { "Value returned!".js }
    }
    Try {
        val result = Const { JsString.def("result") } assign await { functionRef("Printed from inside an async function!".js) }
        Log(result)
    }
    Catch(JsError.def("error")) {
        Log("An error occurred $it")
    }
}
println(syntax)

// Output:
// async function printMessage(message) {
//     console.log(message)
//     throw Error('Thrown error')
//     return 'Value returned!'
// }
// try {
//     const result = await printMessage('Printed from inside an async function!')
//     console.log(result)
// } catch(error) {
//     console.log('An error occurred error')
// }
```