# Modules

## Definition

Modules are a way to store multiple definitions in one place, so the glabal scope in not poluted with thousands of defitions. Under the hood, modules are juste structs whose name starts with a capital letter. Often a module is defined around a data type, like the modules `String` , `Array` or `Struct` .

As mentionned before you can acces to data stored in a module with the dot notation, hence to acces to the `length` function in the `String` module, you will type `String.length`

## Standard modules

Here are the definitions of the standards modules:

- [String module](https://github.com/HellperKK/stoicos-lang/wiki/StringModule)
- [Array module](https://github.com/HellperKK/stoicos-lang/wiki/ArrayModule)
- [Struct module](https://github.com/HellperKK/stoicos-lang/wiki/StructModule)
- [Loop module](https://github.com/HellperKK/stoicos-lang/wiki/LoopModule)
- [Math module](https://github.com/HellperKK/stoicos-lang/wiki/MathModule)
- [Random module](https://github.com/HellperKK/stoicos-lang/wiki/RandomModule)
- [Server module](https://github.com/HellperKK/stoicos-lang/wiki/ServerModule)
- [Game module](https://github.com/HellperKK/stoicos-lang/wiki/GameModule)
- [Json module](https://github.com/HellperKK/stoicos-lang/wiki/JsonModule)
- [DB module](https://github.com/HellperKK/stoicos-lang/wiki/DBModule)


## Creating your own modules

There are two ways of creating a module :

### Struct.module

The function `Struct.module` takes a bloc and evaluates it, taking all definition that are amde during evaluation to put them into a module and return it. For example :

```lisp
(import :Struct)

(def :module (Struct.module {
    (def :x 37)
    (def :y 42)

    (deffun :print [] {
        (println x)
        (println y)
    })
}))

(println module.x) ; 37
(println module.y) ; 42
(module.print) ; print both values captured by the function
```

### Using a file as a module

From a similar principle you can load a file as a module, it will run its code and put all definition inside a module and return it. For example :

```lisp
; deps.txt
(def :x 42)
```

Then you can import that with the `require_module` function

```lisp
; main.txt in the same folder
(def :module (require_module "./deps.txt"))
(println module.x)
```

In addition of being lighter to write (since there is no need to put the code in a bloc), there is also an optimisation in the way of creating module by putting them into a cache. So importing it twice will not rerun the code.

[Next section: Path resolution](https://github.com/HellperKK/stoicos-lang/wiki/PathResolution)
