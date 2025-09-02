## Scope

JavaScript code generation occurs under the `JsScope` class. The scope will provide all the properties and functions you need to write JavaScript code. To start defining JS code anywhere in Kotlin use the `js` function.

```kotlin
val code = js {
    Log("Hello world")
}
```