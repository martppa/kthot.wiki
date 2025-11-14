## Declaration

To declare functions in Kthot use the DSL `Function` function. Functions like every other element require a name. If the name is not provided, it will create a sequential one.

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

To reference a function assign it to a variable. You can invoke it on demand.

### Calling zero argument function

```kotlin
val code = js {
    val printLog = Function("printLog") {
        Log("Called from inside a function")
    }
    
    +printLog()
}
println(code)

// Output:
// function printLog() {
//     console.log('Called from inside a function')
// }
// printLog()
```

### Calling a function with parameters

Calling a function with parameter does not differ from calling a no-parameter function, you just need to pass the parameter just like you would do in Kotlin.

```kotlin
val code = js {
    val printLog = Function(name = "printLog", param1 = JsString.def("text")) { param1 ->
        Log(param1)
    }

    +printLog("Text passed as parameter".js)
}
println(code)

// Output:
// function printLog(text) {
//     console.log(text)
// }
// +printLog("Text passed as parameter")
```

## Returning data

In order to return data from a function call the DSL function `Return` as the last statement of the function's body.

```kotlin
val sumNumbers = Function(
    name = "sumNumbers",
    param1 = JsNumber.def("first"),
    param2 = JsNumber.def("second")) { first, second ->
    Return { first + second }
}

val result = Const { JsNumber.def("result") } assign sumNumbers(1.js, 2.js)
Log(result)

// Output:
// function sumNumbers(first, second) {
//     return first + second
// }
// const result = sumNumbers(1, 2)
// console.log(result)
```

## Functions module

You can build modules with functions in order to be imported. For that you need to install the KSP package.

## Defining a functions module

```kotlin
@JsFunctionFile(name = "JsCustomFunctions")
internal class _CustomFunctionDefinition : JavaScriptModule() {
    @JsAsync
    @JsFunction
    fun getValue(): JsPromise<JsNumber> = JsPromise.syntax(js {
        Return 5.js
    })
}
```