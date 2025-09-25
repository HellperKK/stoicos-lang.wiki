# Map module

Here are the definitions of the Map module:

## empty

An empty map.

## (make [[key1 value1] [key2 value2]...])

Creates a map from an array of pairs of [key value].

## (keys map)

Returns an arrays of the keys of map.

## (values map)

Returns an arrays of the values of map.

## (entries map)

Returns an of the pairs of [key value] of map.

## (get key map)

Returns the value of map corresponding to the key.

## (get_or key default map)

Returns the value of map corresponding to the key of a default value if the key doesn't exist.

## (get_or_fun key f map)

Returns the value of map corresponding to the key of the result of (f) if the key doesn't exist.

## (set key value map)

Sets the value to the key in map.

## (set_fun key f map)

Sets to the key the result of (f value) where value if the current value bound to key.

## (for_each f map)

Applies (f key value) for each key-value pair in map.