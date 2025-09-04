Lambdas in KotlinJSL were designed to behave just like JavaScript lambdas.

## Definition

To define a lambda call the `jsLambda` function and provide arguments definitions. In the example below is defined a two parameter lambda that sums two numbers.

```kotlin
    jsLambda(
        JsString.def("first"),
        JsString.def("second")
    ) { first, second ->
        Return { first + second }
    }
```

## Referencing and call

To save lambda into variables use the `assign` function after a variable declaration.

```kotlin
val sum = Const { JsLambda2.def<JsNumber, JsNumber>(name = "sum") } assign jsLambda(
    JsString.def("first"),
    JsString.def("second")
) { first, second ->
    Return { first + second }
}
Log(sum(5.js, 4.js))

// Output:
// const sum = (first, second) => {
//     return first + second
// }
// console.log(sum(5, 4))
```