There are several packages you can include in your project. Each package has its own commitment that goes from basic Javascript features and types to complex class generation.

## Core

The core package provides basic JavaScript code generation such as basic data types and statements. You can use this package for simple scripts.

To install the core package add this dependency to your gradle file:

`implementation "net.asere.kthot:kthot:$version"`

To initialise the library run:

```kotlin
KthotCore.initialize()
```

## Dom 

The Dom package allows you deal with Javascript DOM.  

To install the Dom package add this dependency to your gradle file:

`implementation "net.asere.kthot:kthot-dom:$version"`

To initialise the DOM library run:

```kotlin
KthotDom.initialize()
```

## Html

 The Html package provides support for Kotlin Html DSL

To install the Html package add the following line to your gradle file:

`implementation "net.asere.kthot:kthot-html:$version"`

## Ksp

The Ksp package grants users the ability to generate new types. Use the Ksp package of KotlinJsl to create JavaScript classes.

To install the Ksp package you must add the following lines to your gradle file:

```
implementation "net.asere.kthot:kthot-ksp:$version"
ksp "net.asere.kthot:kthot-ksp:$version"
```

Important: Make sure you install the Ksp plugin. [KSP Quick Start](https://kotlinlang.org/docs/ksp-quickstart.html)

To initialise the library from KSP run:

```kotlin
Kthot.initialize()
```

## Hello World

Now that you have everything up and ready, let's write our first `Hello World`

```kotlin
fun main() {
    val code = js {
        Log("Hello World")       
    }
    println(code)
}
```


