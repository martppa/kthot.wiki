Data types in Kthot aren't real; they're used to represent and type the syntax. For this reason, each data type has a **builder** registered in a **service locator**. When generic data is used, the builders will allow them to be built when required. Every class created will also have a builder registered.

## Service locator initialisation

To register all types make sure you initialize the library before usage, typically at app start. Library initialization not only registers all builders. It also generate clases and register their types as well.

```kotlin
fun main() {
    // Initialisation code

    Kthot.initialize()

    // Further init code
}
```

## Registering a custom builder

To register a custom builder use the top level function `register`. It's recommended to declare custom registrations before Kthot's initialization, this way you make sure types are registered before.

```kotlin
register(MyCustomType::syntax)

// Kthot initialisation
```

_The syntax function in this case is builder function associated to JavaScript types generated or present in KotlinJsl. You would have to build your own if not present._

### Registering typed builders

`JsArray` is a typed builder. Kthot can't build a `JsArray` object cause it does not know the type. To achieve this, you need to register the type you are dealing with. The example below shows how to register a custom builder for `JsArray` of a `JsPromise` of a `JsNumber`.

```kotlin
register { element, isNullable -> JsArray.syntax<JsPromise<JsNumber>>(value = element, isNullable = isNullable, typeBuilder = ::provide) }
```

## Provide builders

To provide builders stored in the **service locator**, use the top level function`provide`. If the builder is found, it will be returned if not an exception will be raised with a message like the message below.

```
No definition found for $identifier. Make sure you have initialized the dsl. If you did, please make sure the 
object you are trying to provide is a basic type and not a reference and has no type parameters. You must 
provide your own builder for types with type parameters.
```

This means the builder you are looking for was not registered, or, you are trying to provide a non basic type.