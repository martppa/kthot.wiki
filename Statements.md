## If statement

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

## Switch statement

You can define a switch statement as the example below:

```kotlin
val syntax = js {
    val number = Const { JsNumber.def("number") } assign 4.js
    Switch(number) {
        Case(2.js) {
            Log("Es un" + 2)
            Break
        }
        Case(4.js, 8.js) {
            Log("Es un " + 4 + " o un " + 8)
            Break
        }
    }
}
println(syntax)

// Output:
// const number = 4
// switch(number) {
//    case 2:
//        console.log('Es un2')
//        break
//    case 4:
//    case 8:
//        console.log('Es un 4 o un 8')
//        break
// }
```

