# Struct module

Here are the definitions of the Struct module:

## Struct.type

Defines the type of a struct with no constraint.

## (Struct.make [[:key1 value1] [:key2 value2]...])

Creates a map from an array of pairs of [key value] with the keys being symbolss.

## (Struct.build [:key1 :key2 :key3...])

Takes an array of symbols as keys and will return a module that facilitates the creation of structures with thoses keys. The module has two functions, one for creation that takes the in the orders of the keys and one that validates that a struct has at least the required keys.

## (Struct.keys struct)

Returns an arrays of the keys of struct.

## (Struct.values struct)

Returns an arrays of the values of struct.

## (Struct.entries struct)

Returns an of the pairs of [key value] of struct.

## (Struct.get :key struct)

Returns the value of struct corresponding to the key.

## (Struct.get_or :key default struct)

Returns the value of struct corresponding to the key of a default value if the key doesn't exist.

## (Struct.get_or_fun :key f struct)

Returns the value of struct corresponding to the key of the result of (f) if the key doesn't exist.

## (Struct.set :key value struct)

Sets the value to the key in struct.

## (Struct.set_fun :key f struct)

Sets to the key the result of (f value) where value if the current value bound to key in thye struct.