# Loop module

Here are the definitions of the Loop module:

## (Loop.while {block} {blockbis})

Evaluates blockbis while block evaluates to true.

## (Loop.upto min max :i {block})

Evaluates block for all number between min (included) and max (included). Set the vairable named :i to each number.

## (Loop.upto_fun min max f)

Calls f for all number between min (included) and max (included), passing it each value.

## (Loop.upto max min :i {block})

Evaluates block for all number between max (included) and min (included). Set the vairable named :i to each number.

## (Loop.upto_fun max min f)

Calls f for all number between max (included) and min (included), passing it each value.

## (Loop.times num :i {block})

Evaluates block for all number between 0 (included) and num (excluded). Set the vairable named :i to each number.

## (Loop.upto_fun num f)

Calls f for all number between 0 (included) and num (excluded), passing it each value.
