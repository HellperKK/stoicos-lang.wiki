# Data

The main principle in the stoicos programming language is to create and tranform data. This is done
by using functions, which we'll cover in the next section. There are many types of data :

## Immutability

In most programming languages, somme datas are made mutable, witch mean they can change over time. This is nice for performances but can lead to unexpected behaviour we done unproperly. In the stoicos programming language, you can't mutate data. Instead each function will create and return a new data.

## Simple data

Thoses datas are the base brickis of any program.

### Booleans

They can be `true` or `false` , and are usefull when you want to control the flow of the program.

### Numbers

They can be any numerical value, either positive or negative.

### Strings

They are text that is written between double quotes, like `"Hello world!"`.

### Symbols

Thay are like string but are prefixed with a `:` character, like `:hello` . Due to their nature, they
cannot hold spaces and they only have alphanumerical characters and underscores, like `:hello_world`

or `:Hello_world_42` .

## Compound data

Compound data are collections of data that holds multiple values.

### Arrays

They are collections of simple data, and are usefull when you want to store a list of data. They are
written like this `[1 2 3]` , with the elements separated by spaces ans enclosed in square brackets.
The elements can be accessed using indexes, whici is the position of the element in the array, 
starting by 0.

### Maps

A map is a collection of key-value pairs. They does not have a syntax, are are created using builder
functions. They are usefull when you want your values indexed by somthing else than their position.

### Structs

A struct is like a Map, with string as keys. They are convenient for getting itheir values with the
following syntax `my_struct.key`

### Blocks

A block is a collection of statements whose execution is suspended. They are usefull for code whose
execution can be done multiple times, or event 0 times. A block can be writen like this

```lisp
{
  (println "Hello world!")
  (println 42)
  42
}
```

with an list of expressions separated by new lines and enclosed in curly brackets. When a block is
evaluated, each expression isn evaluated in order and the value of the last expression is returned.

[Next section: Prelude](https://github.com/HellperKK/stoicos-lang/wiki/Prelude)
