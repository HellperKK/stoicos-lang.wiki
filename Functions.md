# Functions

Functions are an essential part of the stoicos programming language. They allow you to create or
transform data. A stoicos program is mostly made of function calls, passing some data as input and
getting a new data as output.


## Calling a function

A function is call like this `(my_function arg1 arg2 ...)`. It is
a list of elements enclosed in parenthesis and separated by spaces. The first element is the
function ans the rest are the arguments.


## Defining a function

A function is defined using the `deffun` function. It takes three parameters : a symbol representing
the name of the function, an array of symbols representing the arguments of the function and a block
that is the function body.

For example, you cound write a greeting function like this:

```
(deffun :greeting [:name] {
  (print "Hello ")
  (print name)
  (println "!")
})
```
which takes a name as input and greetis it. Then you can call it like that `(greeting "world")`.


## Functions as data

Functions can be passed as data to other functions, and can be returned from other functions.


[Next section: Variables](https://github.com/HellperKK/stoicos-lang/wiki/Variables)