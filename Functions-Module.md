You can build modules with functions in order to be imported. For that you need to install the KSP package.

## Defining a functions module

```kotlin
@JsFunctionModule(name = "JsCustomFunctions")
internal class _CustomFunctionDefinition : JavaScriptModule() {
    @JsAsync
    @JsFunction
    fun getValue(): JsPromise<JsNumber> = JsPromise.async {
        Return { 5.js }
    }
}
```

## Defining generic functions

Kthot supports generic functions. Make sure the type parameter is bound to a `JsValue` or any of its subclasses. Use `provide` top level function to create generic types.

```kotlin
@JsFunctionModule(name = "JsCustomFunctions")
internal class _CustomFunctionDefinition : JavaScriptModule() {
    @JsAsync
    @JsFunction
    fun getValue(): JsPromise<JsNumber> = JsPromise.async {
        Return { 5.js }
    }

    @JsFunction
    inline fun <reified T : JsArray<JsString>> genericReturningFunction(): T = provide {
        Return { provide(JsArray.value("Element one".js)) }
    }
}
```

## Importing the module

You can import your functions modules anywhere you want. The example below demonstrates how to import the module defined above to be used in a class.

```kotlin
@JsClass(name = "JsFoo")
class FooClass : JavaScriptClass() {

    init {
        importModule(JsCustomFunctions.Module, JsCustomFunctions.Module.getValue)
    }

    @JsFunction
    fun bar(): JsNothing = JsNothing.syntax {
        val result = Const { JsNumber.def("result") } assign await { JsCustomFunctions.getValue() }
        Log(result)
    }
}
```