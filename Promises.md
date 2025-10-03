JsPromise objects are the core of asynchrony in KotlinJs. Every async lambda or function return a `JsPromise` object.

## Creation
Promises can be instantiated using the `new` function. Promises can be declared to return a value or none.

### No result Promises.

To define a promise that returns no value, declare it as promise of `JsNothing`. `JsNothing` is the equivalent to `Unit` type in Kotlin. The `new` function receives a lambda with 2 lambda as parameters. To call `onSuccess` at promises that return `JsNothing` use the object `JsEmpty`. `JsEmpy` is an object of type `JsNothing` and has no impact on the syntax.

```kotlin
val promise = Const { JsPromise.def<JsNothing>() } assign JsPromise.new { onSuccess, onFailure ->
    Log("Code executed inside the lambda")
    +onSuccess(JsEmpty)
}

// Output:
// const promise_3 = new Promise((onSuccess, onError) => {
//    console.log('Code executed inside the lambda')
//    onSuccess()
// })
```

_`Undefined` is a `JsNothing`_

### Result Promises

Any other of result can just be specified.

```kotlin
val promise = Const { JsPromise.def<JsNumber>() } assign JsPromise.new { onSuccess, onFailure ->
    Log("Code executed inside the lambda")
    +onSuccess(5.js)
}

// Output:
// const promise_3 = new Promise((onSuccess, onError) => {
//    console.log('Code executed inside the lambda')
//    onSuccess(5)
// })
```

You can also create a promise using `JsLambda` objects

```kotlin
val promise = Const { JsPromise.def<JsString>("promise") } assign JsPromise.new(
    jsLambda(
        param1 = JsLambda1.def("onResolve"),
        param2 = JsLambda1.def("onError")
    ) { onResolve, onError ->
        +onResolve(JsString.value("Emitted with in promise"))
    }
)

// Output:
// const promise = new Promise((onResolve, onError) => {
//    onResolve('Emitted with in promise')
// })
```

## Retrieving value from the promise

You can get the promise result 

