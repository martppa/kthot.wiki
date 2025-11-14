## Setup

Javascript classes are generated and stored by default in a folder called "js". You can change that folder, for example, to the public folder of you server, by changing the path in the initial initialization.

```kotlin
Kthot.setConfig(JsInitConfig(jsOutputPath = "public/js")).initialize()
```

## Simple Definition

To define a JavaScript class define a Kotlin class like below. The respecive JavaScript class will be generated at runtime.

```kotlin
@JsClass
class Foo : JavaScriptClass()
```

### Declaration tip

_Since these Kotlin classes destined to generate JavaScript classes are not usable, I prefer to make them internal and add an underscore at the beggining. It will make it harder to appear in code suggestion. Something like:_

```kotlin
@JsClass(name = "JsFoo")
internal class _FooJsDefinition : JavaScriptClass()
```

Since JsClass annotation's name parameter is assigned, the generated JavaScript class is named as its value.

## Complex declaration

You can declare total functional classes just like you would do in Kotlin.

### Data object classes

To declare complex classes like data classes by specifiying their properties. Notice the usage of `lateinit` modifier to avoid initialization
requirement. Make sure declaration type of paramters are references. Only references can be assigned.

```kotlin
@JsClass(name = "JsFoo")
internal class _FooJsDefinition : JavaScriptClass() {
    @JsProperty
    lateinit var bar: JsStringRef
}
```

### Classes with constructor

To declare classes with constructors where to pass paramteres you must define the class in the following way. Use the `This` extension value to refer to `this` Javascript pointer.

```kotlin
@JsClass(name = "JsFoo")
internal class _FooJsDefinition @JsConstructor constructor(
    @JsProperty
    val boo: JsNumberRef,
    @JsProperty
    val tik: JsBooleanRef,
) : JavaScriptClass() {

    init {
        Constructor {
            This.boo assign boo
            This.tik assign tik
        }
    }
}
```

### Defining functions

Functions must always return a JsSyntax, no matter the type, but its syntax variant. 

**Simple function declaration**

Declaration of a function with no parameter and no return value.

```kotlin
@JsClass(name = "JsFoo")
internal class _FooJsDefinition : JavaScriptClass() {

    @JsFunction
    fun bark() = js { 
        Log("foo")
    }
}
```

**Returning function**

Declaration of a class with a function that receives two parameters and sum them returning the result.

```kotlin
@JsClass(name = "JsFoo")
internal class _FooJsDefinition : JavaScriptClass() {

    @JsFunction
    fun sum(value1: JsNumber, value2: JsNumber): JsNumber = JsNumber.syntax(js {
        Return { value1 + value2 }
    })
}
```

When defining a returning value function, you must specify the return value type. Create the body of the function using the `syntax` builder extension function of the type passing a custom sintax using the `js` function.

## Hierarchy

To define a child class in JavaScript define and extend it from another JavaScript class. Make sure you provide super class parameters by calling `Super` function inside the constructor.

```kotlin
@JsClass(name = "JsBar")
internal open class _BarJsDefinition @JsConstructor constructor(
    @JsProperty
    open val value1: JsStringRef
) : JavaScriptClass() {

    init {
        Constructor {
            This.value1 assign value1
        }
    }
}

@JsClass(name = "JsFoo")
internal class _FooJsDefinition @JsConstructor constructor(
    value1: JsStringRef,
    @JsProperty
    val childValue: JsNumberRef,
) : _BarJsDefinition(value1) {

    init {
        Constructor {
            Super(value1)
            This.childValue assign childValue
        }
    }

    @JsFunction
    fun sum(value1: JsNumber, value2: JsNumber): JsNumber = JsNumber.syntax(js {
        Return { value1 + value2 }
    })
}
```

## Instance of

You can apply `instanceOf` instruction by calling `InstanceOf` operator.

```kotlin
val script = js {
    val number = Const { JsNumber.def("number") } assign 10.js
    Log(number instanceOf jsTypeOf(JsNumber::class))
}
println(script)
```

## Casting

There are no restrictions on casting. You can cast any type to another by building the new type using its syntaxical builder and passing the value you want to cast.

```kotlin
fun main() {
    val script = js {
        val number = Const { JsNumber.def("numberValue") } assign 10.js
        val stringNumber = Const { JsString.def("stringNumber") } assign JsString.syntax(number)
        Log(stringNumber)
    }
    println(script)
}
```

## Importing other modules

Every created class or functions module has a companion `Module` object. You can import the Module using `importModule` function in the constructor block.

```kotlin
@JsFunctionModule(name = "JsRepoDataSource")
internal class _RepoFetchJsDefinition : JavaScriptModule() {
    init {
        importModule(JsRepo.Module)
        importModule(JsFetchData.Module)
    }

    @JsAsync
    @JsFunction
    fun fetchRepos(): JsPromise<JsArray<JsRepo>> = JsPromise.syntax(js {
        val data = Const { JsFetchData.def("data") } assign JsFetchData.new()
        data.method assign FETCH_METHOD_GET
        val response = Const { JsResponse.def<JsArray<JsRepo>>("response") } assign await {
            JsFetch.fetch(
                url = "https://api.github.com/orgs/microsoft/repos".js,
                data = data
            )
        }
        Return { response.json() }
    })
}
```

### Importing a module from Html DSL

Each generated JavaScript module, no matter whether it’s a class or functions module, it can be accessed using its companion object `Module`. Pass it to the `Import` function in order to import it. Optionally, you can provide the desired elements you want to import. If not specified, all of them will then be included. In the example below, we are importing the function `fetchRepos` of the module `JsRepoDataSource`.

```kotlin
// Previous Html DSL code
jslScript {
  Import(JsRepoDataSource.Module, JsRepoDataSource.Module.fetchRepos)
// Further Kthot script
```

