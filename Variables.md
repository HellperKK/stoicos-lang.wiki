# Variables

Variables are a way to store data in the stoicos programming language. They are usefull for giving
names to data and for keeping track of it, or for using the data à multiple places.

## How to use

They are created like this `(def :my_var 42)` and can be used like this `my_var` . 
Notice the `:` character before the variable name in the declaration. This is because in the first case we are
referencing the variable itself by its name and in the second case we are referencing the value of
the variable.

## Variable grammar

There are two types of name a variable can have: The first one is made by a letter or an underscore followed by 0 or more letters, underscores and digits.
Like `a_number`, `a_number_42` or `A_SCREAMING_NAME`.
The second one is made of one or more symbols from this list: `!`, `%`, `&`, `*`, `+`, `/`, `<`, `=`, `>`, `?`, `^`, `|`, `\`, `~`, `§`, `£`, `µ`, or `¤`

## No keywords

Is the Stoicos programming language there are no keywords, everything that looks like a variable is
one. This makes the language consistent. For examples, the boolean values `true` and `false` are just
variables.

### Making aliases

Since everything that looks like a variable is one, it can be easily aliased by creating a new variable. For example, if you
don't like the function name `deffun` you can write `(def :fn deffun)` and use `fn` instead.

[Next section: Datas](https://github.com/HellperKK/stoicos-lang/wiki/Datas)
