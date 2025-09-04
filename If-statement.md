You can declare `if` statements using the `If` dsl function.

```kotlin
val bool0 = Const { JsBoolean.def() } assign true
val bool1 = Const { JsBoolean.def() } assign false
val bool2 = Const { JsBoolean.def() } assign true

If ((!bool0 and bool1) or (bool1 and bool2)) {
    Log("and!")
}
ElseIf (bool0 or (bool1 or bool2)) {
    Log("or!")
}
ElseIf((bool0 or bool1) or bool2) {
    Log("or!")
}
Else {
    Log("else!")
}

// Output
// if ((!boolean_0 && boolean_1) || (boolean_1 && boolean_2)) {
//     console.log('and!')
// }
// else if (boolean_0 || (boolean_1 || boolean_2)) {
//    console.log('or!')
// }
// else if ((boolean_0 || boolean_1) || boolean_2) {
//    console.log('or!')
// }
// else {
//    console.log('else!')
// }
```

Alternatively you can use the standard way.

```kotlin
+jsIf((!bool0 and bool1) or (bool1 and bool2)) {
    Log("and!")
}.jsElseIf(bool0 or (bool1 or bool2)) {
    Log("or!")
}.jsElseIf((bool0 or bool1) or bool2) {
    Log("or!")
}.jsElse {
    Log("else!")
}
```