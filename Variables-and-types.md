## Types

Kthot operates with all JavaScript basic types:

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

A value type object is a reference to a value itself. In the example below, the value of `foo` variable is literally `5`.

```kotlin
val code = js {
    val foo = JsNumber.value(5)
    +foo
}
println(code)

// Output:
// 5
```

**String placeholders**

Sometimes you may want to place values within string values. To achieve this, place placeholders inside the string value. Use `#` + position indicator to define a placeholder.

```kotlin
val error = Const { JsError.def("error") } assign JsError.new("Internal failure")
Log(JsString.value("An error occurred: #0", error))

// const error = new Error('Internal failure')
// console.log(`An error occurred: ${error}`)
```

You can change the holder character by specifying it

```kotlin
val error = Const { JsError.def("error") } assign JsError.new("Internal failure")
Log(JsString.value("An error occurred: _0", error, holder = "_"))
```

## Variable declaration

To declare a variable you must create a variable definition using `def` function and then calling `declare`

```kotlin
    val foo = +JsNumber.def("foo")
        .declare(DeclarationType.Let)
```

The code above will produce

```javascript
    let foo
```

### Assigning a variable

Use the `assignValue` extension function to assign a value to a variable

```kotlin
    val foo = +JsNumber.def("foo")
        .declare(DeclarationType.Let)
    +foo.assignValue(5)

    // Output:
    // let foo
    // foo = 5
```

You can as well do inline assignation

```kotlin
    val foo = +JsNumber.def("foo")
        .declare(DeclarationType.Let)
        .assignValue(5)
    
    // Output:
    // let foo = 5
```

### Variable assignation using DSL

It's recommended to use DSL functions to achieve the same result a bit simpler

```kotlin
    val foo = Let { JsNumber.def("foo") } assign 5

    // Output:
    // let foo = 5
```

### Referencing variables

In previous sample codes a Kotlin variable named `foo` is created. It references the defined JavaScript variable. In the code below `foo` is printed using the DSL function `Log`.


```kotlin
    val foo = Let { JsNumber.def("foo") } assign 5
    Log(foo)

    // Output:
    // let foo = 5
    // console.log(foo)
```

### Type safety

Kthot is completely type-safe. Assigning incompatible types is not allowed.

```kotlin
val foo = Let { JsNumber.def("foo") } assign JsString.value("Hi") // This will not compile!
```