# Functions

Functions are an essential part of the stoicos programming language. They allow you to create or
transform data. A stoicos program is mostly made of function calls, passing some data as input and
getting a new data as output.

## Calling a function

A function is call like this `(my_function arg1 arg2 ...)` . It is
a list of elements enclosed in parenthesis and separated by spaces. Having one space between each element is **mandatory**. The first element is the
function and the rest are the arguments. A function can take more arguments that needed and will ignore the surplus.
For example, when writing `(println "hello world!")` you called the function `println` with the string `"hello world"` as a parameter

## Defining a function

A function is defined using the `deffun` function. It takes three parameters : a symbol representing
the name of the function, an array of symbols representing the arguments of the function and a block
that is the function body.

For example, you cound write a greeting function like this:

```lisp
(deffun :greeting [:name] {
  (print "Hello ")
  (print name)
  (println "!")
})
```

which takes a name as input and greets it. Then you can call it like that `(greeting "world")`.

You can also use the alis `fn` for the function `deffun`.

## Functions as data

Functions can be passed as data to other functions, and can be returned from other functions.

## Suspended application

When prefixing a function name with a `#`, you generate a new function with suspended application. Instead of returning a result it will all ways return a new function, capturing the arguments you have passed and that will ask the remaning arguments to return the result.

Let see with some examples:

```lisp
(def :sum (+ 14 28)); regular application.
(def :plus14 (#+ 14)); generates a function that takes on argument and adds 14 to it.
(def :gives42 (#+ 14 28)); generates a function that returns 42.
```

If you are familiar with functionnal programming, the idea is close to partial application.

### Usage example

One great example for the suspended application is the `|>` operator. It takes a value and an array of functions with only one parameter.
With suspended application you can generate functions that take less arguments thant the function you input, like in the example above where `(#+ 14)`
transofrms a two arguments functions into a single argument one.
So, for instance, if I a a value (e.g 13) that I whan to add 1, then multiply by 5 and substracts 28. Instead of writing `(- (* (+ 13 1) 5) 28)` 
which is not that readable. i can write instead:
```lisp
(|> 13 [
  (#+ 1)
  (#* 5)
  (fun [:x] {(- x 28)})
])
```
Which is more readable since the functions are writtent in the right order, as opposed as the first example.

[Next section: Variables](https://github.com/HellperKK/stoicos-lang/wiki/Variables)
