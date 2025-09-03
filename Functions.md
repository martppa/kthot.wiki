## Declaration

To declare functions in KotlinJSL use the DSL `Function` function. Functions like every other element require a name. If the name is not provided, it will create a sequential one.

### No argument function

Creating a no-argument function is quite simple. 

```kotlin
val code = js {
    Function("printLog") {
        Log("Called from inside a function")
    }
}
println(code)

// Output:
// function printLog() {
//     console.log('Called from inside a function')
// }
```

It could be even simpler if you decide not to provide a name. It's ok if you don't care debugging random functions (in this case) or random variable names.

```kotlin
val code = js {
    Function {
        Log("Called from inside a function")
    }
}
println(code)

// Output:
// function function_3() {
//     console.log('Called from inside a function')
// }
```

### Function with arguments

Declaring a function with one or more arguments is similar to the zero arguments function. You just need to specify the argument definition.

```kotlin
val code = js {
    Function(name = "printLog", param1 = JsString.def("text")) { param1 ->
        Log(param1)
    }
}
println(code)

// Output:
// function printLog(text) {
//     console.log(text)
// }
```

Apply the same for up to 5 arguments.

## Referencing a function

