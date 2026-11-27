# Prelude

## (import :Module)

Imports a module, like `(import :Math)` , and stores it in a variable of the same name.

Here's the list a avaliable modules:

* Struct
* Map
* Type
* Loop
* Math
* Canva

## (if condition {block} {elseblock})

Executes the block if the condition is true, otherwise executes the else block. Returns the value of the executed block.

Example

```
(if (== 1 2)
  {(println "Hello world!")}
  {(println "Goodbye world!")} ; prints "Goodbye world!" since 1 != 2 and returns unit.
)

(println (if true
  {42} ; return 42 that is then printed
  {37}
))
```

## (cond [ [{condition} {block} ] [ {condition2} {block2} ] ...])

Iterates throught an array of pairs [{condition} {block}] utill the condition is true. Returns the value of the corresponding block after execution.

Example

```
(cond [
  [{(== 1 2)} {(println "Hello world!")}]
  [{(== 1 1)} {(println "Goodbye world!")}] ;prints "Goodbye world!" and returns unit.
  [true {(println "Not reached")}]
])
```

## (switch value [ [test {block} ] [ test2 {block2} ] ...])

Tests a value against an array of pairs [test {block}], and executes the corresponding block if the test is true. Returns the value of the corresponding block after execution.

Example

```
(switch 42 [
  [37 {(println "Hello world!")}]
  [42 {(println "Goodbye world!")}] ;prints "Goodbye world!" and returns unit.
  [0 {(println "Not reached")}]
])
```

(## fun [:arg1 :arg2 ...] {block})

Generates an anonymous function.

Example

```
(fun [:a :b] {
  (println a)
  (println b)
})
```

(## enum [:name1 :name2 ...])

Generates a string enum.

Example

```
(enum [:RED :GREEN :BLUE])
```

## (println value)

Converts a value into a string then prints it to the console with a new line.

## (print value)

Converts a value into a string then prints it to the console without a new line.

## (debug value)

Prints a value for debugging.

## (type :name type)

Sets the type of a variable `name` .

## (def :name value)

Sets the value of a variable `name` .

Example

```
(def :my_var 42)
```

## (deffun :name [:arg1 :arg2 ...] {block})

Generates a named function.

Example

```
(deffun :greeting [:name] {
  (println "Hello ")
  (println name)
  (println "!")
})
```

## (bind [:name1 :name2] [value1 value2])

Sets an arrays of variables to an arrays of values.

Example 

```
(bind [:a :b] [1 2])
(println b); prints 2
```

## (+ arg1 arg2)

Adds two numbers together.

## (- arg1 arg2)

Substracts two numbers together.

## (* arg1 arg2)

Multiplies two numbers together.

## (/ arg1 arg2)

Divides two numbers together.

## (// arg1 arg2)

Divides two numbers together and returns the integer part of the result.

## (** arg1 arg2)

Raises arg1 to the power of arg2.

## (% arg1 arg2)

Divides two numbers together and returns the remainder of the division.

## (== arg1 arg2)

Checks if two values are equal.

## (!= arg1 arg2)

Checks if two values are not equal.

## (< arg1 arg2)

Checks if arg1 is less than arg2.

## (<= arg1 arg2)

Checks if arg1 is less than or equal to arg2.

## (> arg1 arg2) 

Checks if arg1 is greater than arg2.

## (>= arg1 arg2)

Checks if arg1 is greater than or equal to arg2.

## (<=> arg1 arg2)

Compares two values. Returns -1 if arg1 is less than arg2, 0 if they are equal and 1 if arg1 is greater than arg2.

## (&& arg1 arg2)

Checks if both arg1 and arg2 are true. Returns true if both are true, false otherwise.

## (|| arg1 arg2)

Checks if either arg1 or arg2 is true. Returns true if either is true, false otherwise.

## (! arg1)

Reverse arg1. Returns true if arg1 is false, false otherwise.

## (parse_int arg1)

Converts a string to an integer.

## (parse_float arg1)

Converts a string to a float.

## (eval arg1)

Evaluates a block.

## (|> value [fun1 fun2 ...])

Pipes a value through a series of functions. Returns the value of the last function.

Example

```lisp
(|> "10"
  [
    parseInt; parse into 10
    (#Array.make_range 0) ; makes [0 1 2 3 4 5 6 7 8 9]
    (#Array.map (fun [:x] {(* x x)})) ; square every values in the array
    (#Array.reduce + 0) ; sum the array
    println ; print the result
  ]
)
```

## (to_string value)

Converts a value to string.

[Next section: Modules](https://github.com/HellperKK/stoicos-lang/wiki/Modules)