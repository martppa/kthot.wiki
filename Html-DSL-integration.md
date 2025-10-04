## Installation

In order to include the DSL support for Kotlin Html DSL, add the following dependencies to your project build.gradle file.

```groovy
dependencies {
    implementation "net.asere.kotlin:js-dsl-html:$version"
}
```

## Integration

Javascript code can be integrated with the Html DSL using `jslScript` function. In the example below, the function reference is defined in a higher scope to allow nested code access it. Notice that the same name was used.

```Kotlin
val html = createHTML().html {
    val showAlert = JsFunction1Ref<JsString>("showAlert")
    head {
        jslScript {
            Function(name = "showAlert", JsString.def("message")) {
                +Window.alert(it)
            }
        }
    }
    body {
        button {
            onClick = "${showAlert("Hello World!".js)}"
            +"Click me"
        }
    }
}
println(html)

// Output:
// <html>
//  <head>
//    <script>
//        function showAlert(message) {
//           window.alert(message)
//        }
//    </script>
//  </head>
//  <body>
//    <button onclick="showAlert('Hello World!')">Click me</button>
//  </body>
// </html>
```