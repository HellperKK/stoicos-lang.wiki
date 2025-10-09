# Array module

Here are the definitions of the Array module:

## Array.empty

Same à the litteral [];

## Array.type

The type representation of an array of mixed values.

## (Array.of t)

Build an array type where all values are of type t.

## (Array.make x value)

Creates an array of size x filled with value.

## (Array.make_fun x f)

Creates an array of size x and populate with the result of (f i) where i is the index of the cell.

## (Array.make_range min max)

Create an array of indegers from min (included) to max (excluded).

## (Array.singleton value)

Same as `[value]` .

## (Array.set i value arr)

Sets value to the cell i of array arr.

## (Array.set i f arr)

Sets (f val) to the cell i of array arr with val being the current value.

## (Array.push value arr)

Push value at the end of arr.

## (Array.pop arr)

Removes the last value of arr.

## (Array.unshift value arr)

Push value at the start of arr.

## (Array.shift arr)

Removes the first value of arr.

## (Array.splice index count replacement arr)

Removes count cells in arr staring at index and push the content of replacerment instead.

## (Array.fold_left f base arr)

Iterates through arr calling (f base v) with v being each value in arr and base begin replaced by the result of the previous call of f. Returns the last restul of f call.

## (Array.fold_right f base arr)

Same as fold_left in reverse order.

## (Array.map f arr)

Replaces all values of array with a call to f with that value passed as a parameter.

## (Array.filter f arr)

Removes each value of arr where (f value) returns false.

## (Array.for_each f arr)

Apply f to each value of arr.

## (Array.includes value arr)

Tells if value is in arr.

## (Array.any f arr)

Tells if there is a value in arr for wich (f value) retruns true.

## (Array.all f arr)

Tells if for all values in arr (f value) retruns true.

## (Array.get index arr)

Get the value in arr at position index.

## (Array.get_or index default arr)

Get the value in arr at position index or default if the index is invalid.

## (Array.get_or_fun index f arr)

Get the value in arr at position indexor (f) if the index is invalid.

## (Array.slice min max arr)

Get all the values in arr between position min (included) and max (excluded).

## (Array.sub start lenght arr)

Get length values in arr staring at start position.

## (Array.join sep arr)

Stringify each value in arr and then join them with sep between each values.

## (Array.concat arr arr2)

Concatenates arr and arr2

## (Array.length arr)

Gives the numbers of elements of arr

## (Array.sort f arr)

Sorts arr with a function f that takes two parameters and returns 0 if the values are equal, a negative number if the first parameter is smaller or a positive one if it's bigger.
