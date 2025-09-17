You can create async functions and lambdas using their respective builders and then await them.

## Async function

To create any async lambda use the async builders

### No returning async lambda with no parameter

```kotlin
val lambda = Const { JsLambda0.asyncDef() } assign jsAsyncLambda {
   Log("Printed from within an async lambda!")
}

// Output:
    // const lambda_3 = async () => {
    //    console.log('Printed from within an async lambda!')
    // }
    // lambda_3().then()
```

