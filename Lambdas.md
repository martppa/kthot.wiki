Lambdas in KotlinJSL were designed to behave just like JavaScript lambdas.

## Definition

To define a lambda call the `jsLambda` function and provide arguments definitions. In the example below is defined a lambda that sums two numbers.

```kotlin
    jsLambda(
        JsString.def("first"),
        JsString.def("second")
    ) { first, second ->
        Return { first + second }
    }
```