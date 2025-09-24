# String module

Here are the definitions of the String module

## type

The string type representation.

## (uppercase str)

Replaces all letter in str with uppercase ones.

## (lowercase str)

Replaces all letter in str with lowercase ones.

## (capitalize str)

Replaces the first letter in str with uppercase one and the rest in lowercase.

## (title str)

Same that capitalize but for each word in str instead of the whole string.

## (make x str)

Build a string of x times str.

Example:

```
(String.make 2 "ha"); "haha"
```

## (make_fun x f)

Build a string of x times the result of `(f n)` where n is the nth time f has been called.

Example:

```
(String.make_fun 3 (fun [:n] {(to_string (* n 14))})); "01428"
```

## (get n str)

Get the nth char of str.

## (slice min max str)

Get all the chars in str between position min (included) and max (excluded).

## (sub start lenght str)

Get length chars in str staring at start position.

## (split sep str)

Cut str into an array of string whith sep as the separator.

Example:

```
(String.split " and "  "good and bad and yellow"); ["good" "bad" "yellow"]
```

## (concat str str2)

Concatenates str and str2.

## (replace pattern replacement str)

Replaces the first occurence of pattern in str with replacement.

## (replace_all pattern replacement str)

Replaces all occurences of pattern in str with replacement.

## (format str values)

Formats a string replacing all occurencies of the pattern {n} with the nth value of values.

Example:

```
(String.format "My name is {0} and I'm {1} years old" ["Paul" 42]); "My name is Paul and I'm 42 years old"
```

## (length str)

Get the number of characters in str.

## (reverse str)

Reverse str.

## (includes substring str)

Tells if str contrains substring
