## Installation

To get access to the JavaScript DOM add the following dependency to your gradle file.

```groovy
implementation "net.asere.kotlin:js-dsl-dom:$version"
```

### Accessing the DOM

The DOM package grants developers access to the typed JavaScript DOM classes. The example below demonstrates how to access a button and set an in click event.

```kotlin
val result = createHTML().html {
    head {
        jslScript {
            val button = Const { JsButton.def("button") } assign Document.getElementById("button")
            +button.setOnClick {
                Log("Clicked!")
            }
        }
    }
    body {
        button {
            id = "button"
            +"Click me"
        }
    }
}
println(result)

// Output:
//<html>
//  <head>
//    <script>
//      const button = document.getElementById('button')
//      button.addEventListener('click', (event) => {
//        console.log('Clicked!')
//      })
//    </script>
//  </head>
//  <body>
//    <button id="button">Click me</button>
//  </body>
//</html>
```