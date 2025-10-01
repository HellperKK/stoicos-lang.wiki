# Map module

Here are the definitions of the Map module:

## Map.empty

An empty map.

## (Map.make [[key1 value1] [key2 value2]...])

Creates a map from an array of pairs of [key value].

## (Map.keys map)

Returns an arrays of the keys of map.

## (Map.values map)

Returns an arrays of the values of map.

## (Map.entries map)

Returns an of the pairs of [key value] of map.

## (Map.get key map)

Returns the value of map corresponding to the key.

## (Map.get_or key default map)

Returns the value of map corresponding to the key of a default value if the key doesn't exist.

## (Map.get_or_fun key f map)

Returns the value of map corresponding to the key of the result of (f) if the key doesn't exist.

## (Map.set key value map)

Sets the value to the key in map.

## (Map.set_fun key f map)

Sets to the key the result of (f value) where value if the current value bound to key.

## (Map.for_each f map)

Applies (f key value) for each key-value pair in map.