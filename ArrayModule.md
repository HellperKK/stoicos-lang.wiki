# Array module

Here are the definitions of the Array module:

## type

The type representation of an array of mixed values.

## (of t)

Build an array type where all values are of type t.

## (make x value)

Creates an array of size x filled with value.

## (make_fun x f)

Creates an array of size x and populate with the result of (f i) where i is the index of the cell.

## (make_range min max)

Create an array of indegers from min (included) to max (excluded).

## (singleton value)

Same as `[value]` .

## (set i value arr)

Sets value to the cell i of array arr.

## (set i f arr)

Sets (f val) to the cell i of array arr with val being the current value.

## (push value arr)

Push value at the end of arr.

## (pop arr)

Removes the last value of arr.

## (unshift value arr)

Push value at the start of arr.

## (shift arr)

Removes the first value of arr.

## (splice index count replacement arr)

Removes count cells in arr staring at index and push the content of replacerment instead.

## (fold_left f base arr)

Iterates through arr calling (f base v) with v being each value in arr and base begin replaced by the result of the previous call of f. Returns the last restul of f call.

## (fold_right f base arr)

Same as fold_left in reverse order.

## (map f arr)

Replaces all values of array with a call to f with that value passed as a parameter.

## (filter f arr)

Removes each value of arr where (f value) returns false.

## (for_each f arr)

Apply f to each value of arr.

## (includes value arr)

Tells if value is in arr.

## (any f arr)

Tells if there is a value in arr for wich (f value) retruns true.

## (all f arr)

Tells if for all values in arr (f value) retruns true.

## (get index arr)

Get the value in arr at position index.

## (get_or index default arr)

Get the value in arr at position index or default if the index is invalid.

## (get_or_fun index f arr)

Get the value in arr at position indexor (f) if the index is invalid.

## (slice min max arr)

Get all the values in arr between position min (included) and max (excluded).

## (sub start lenght arr)

Get length values in arr staring at start position.

## (join sep arr)

Stringify each value in arr and then join them with sep between each values.

## (concat arr arr2)

Concatenates arr and arr2

## (length arr)

Gives the numbers of elements of arr

## (sort f arr)

Sorts arr with a function f that takes two parameters and returns 0 if the values are equal, a negative number if the first parameter is smaller or a positive one if it's bigger.
