# String module

Here are the definitions of the String module

## String.type

The string type representation.

## (String.uppercase str)

Replaces all letter in str with uppercase ones.

## (String.lowercase str)

Replaces all letter in str with lowercase ones.

## (String.capitalize str)

Replaces the first letter in str with uppercase one and the rest in lowercase.

## (String.title str)

Same that capitalize but for each word in str instead of the whole string.

## (String.make x str)

Build a string of x times str.

Example:

```
(String.make 2 "ha"); "haha"
```

## (String.make_fun x f)

Build a string of x times the result of `(f n)` where n is the nth time f has been called.

Example:

```
(String.make_fun 3 (fun [:n] {(to_string (* n 14))})); "01428"
```

## (String.get n str)

Get the nth char of str.

## (String.slice min max str)

Get all the chars in str between position min (included) and max (excluded).

## (String.sub start lenght str)

Get length chars in str staring at start position.

## (String.split sep str)

Cut str into an array of string whith sep as the separator.

Example:

```
(String.split " and "  "good and bad and yellow"); ["good" "bad" "yellow"]
```

## (String.concat str str2)

Concatenates str and str2.

## (String.replace pattern replacement str)

Replaces the first occurence of pattern in str with replacement.

## (String.replace_all pattern replacement str)

Replaces all occurences of pattern in str with replacement.

## (String.format str values)

Formats a string replacing all occurencies of the pattern {n} with the nth value of values.

Example:

```
(String.format "My name is {0} and I'm {1} years old" ["Paul" 42]); "My name is Paul and I'm 42 years old"
```

## (String.length str)

Get the number of characters in str.

## (String.reverse str)

Reverse str.

## (String.includes substring str)

Tells if str contrains substring
