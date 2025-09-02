KotlinJSL has two main entities you must consider, the scope and the elements. Elements are being rendered within scopes to generate the desired JavaScript code.

## Scope

JavaScript code generation occurs under the `JsScope` class. The scope will provide all the properties and functions you need to write JavaScript code. To start defining JS code anywhere in Kotlin use the `js` function.

```kotlin
val code = js {
    // DSL code here
}
println(code)
```

## Elements

JsElement is the basic type of KotlinJsl. Every library object extends the JsElement class. Add JsElements to the scope to build the JavaScript syntax. To add any element to a scope use the unary plus `+` operator. In the sample below a "Hello World" is printed.

```kotlin
val code = js {
    +console.log("Hello world")
}
println(code)
```

The generated `code` object is a JsSyntax which is indeed a JsElement.

## DSL

The library includes DSL functions. These functions usually refer to JavaScript reserve words. DSL functions were created to make code generation more idiomatic. When using DSL functions the unary plus operator `+` is not needed. The example below describe the same "Hello World" example but using the DSL function `Log`.

```kotlin
val code = js {
    Log("Hello world")
}
println(code)
```

The DSL function `Log` replaces the `+console.log` making is easier to read and understand.

## Syntax

Complex statements will always return a JsSyntax object or derivates. JsSyntax implements JsElement, make sure you use the unary plus `+` operator to add the syntax to the scope.
