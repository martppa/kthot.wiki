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

A definition type object refers to a declaration of a variable. To create a definition you need to call the static extension function `def` and provide a name to your variable. If a name is not provided, a sequential name will be created. Provided names must comply JavaScript naming policy. Definition objects are required, for example, at variable declaration.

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

### References

A reference type object refers to a variable or JavaScript statement that results in a value reference. To declare a reference use the static extension `ref`. If you don't provide a name, a sequential name will be provided. There's no restriction for a reference name.

```kotlin
val code = js {
    val foo = JsString.ref("foo")
    +foo
}
println(code)
```

### Syntax

A syntax type object behaves like references (a syntax is a reference), however, it's intended to deal with more complex statements. To create a syntax based object use the static extension function `syntax` at any type. When creating a syntax reference you must provide a value. This value refers to the actual JavaScript statement.

```kotlin
val code = js {
    val foo = JsString.syntax("foo")
    +foo
}
println(code)
```

### Value

A value type object is reference to a value itself. In the example below, the value of `foo` variable is literally `5`.

```kotlin
val code = js {
    val foo = JsNumber.value(5)
    +foo
}
println(code)
```
