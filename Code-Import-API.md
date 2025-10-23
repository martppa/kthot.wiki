Kthot allows you import JavaScript code to be used with its syntax. In the example below is shown how to import a minimum version of `fetch` api. It's sumilar to standard class definition API.

## Class import

When defining an API class you may provide a name for the generated class. If a name is not provided, the generated class will be named after the original class.

```kotlin
@JsApiClass(name = "JsResponse")
private interface _FetchResponseApi<T : JsValue> {
    @JsFunction
    fun json(): JsPromise<T>

    @JsProperty
    val status: JsNumber
}
```

## Function import

Importing functions is done via class or interface.

```kotlin
@JsApiFunctionClass(name = "JsFetch")
private interface _FetchFunctionApi {
    @JsFunction
    fun <T : JsValue> fetch(url: JsString): JsPromise<JsResponse<T>>
}
```

## Import url

Defining code that is not integrated in JavaScript standard library you can set the url of the code using the `import` parameter of the annotation.