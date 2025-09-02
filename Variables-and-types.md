## Types

KotlinJsl operates with all JavaScript basic types:

### Basic types

* JsBoolean: Primitive `boolean` type
* JsString: JavaScript `string` type
* JsNumber: Primitive `number` type
* JsArray<T>: A generic interpretation of JavaScript `array`

### Object types

* JsError: interpretation of JavaScript `error`
* JsObject: Root of complex objects. Represents an `object` in JavaScript

## Variables

There are several ways of declaring and dealing with types in KotlinJsl. You can treat types as a **definition**, a **reference**, a **value** or a **syntax**.

### Definition

A definition type object refers to a declaration of a variable. To create a definition you need to call the static extension function `def` and provide a name to your variable. If a name is not provided, a sequential name will be created.

```kotlin
val code = js {
    val foo = JsString.def("foo")
    +foo
}
println(code)
```

The `foo` Kotlin variable points to JavaScript `string` definition variable. This code will generate the `foo` variable. Note the unary plus `+` operator is called on `foo`.

```javascript
    foo
```

On definitions, the operator can also be called at assignation, leading to the same result.

```kotlin
val code = js {
    val foo = +JsString.def("foo")
    foo
}
println(code)
```


