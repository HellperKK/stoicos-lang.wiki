# Game module

Here are the definitions of the Game module:

## Server.mimes

A struct containing the minime types for diffrents data type. For example `Server.mimes.html` is equal to "text/html".

## (Game.start module)

Start a from a module that requires the following properties :

- `title`: The title of the game window.
- `width`: The width of the game window.
- `height`: The height of the game window.
- `inital_state`: The initial state of the game, that should hol all values that can be "mutated" during the game.
- `update`: A function that takes two parameters, the current state and a input object and returns a new updated state.
- `draw`: A function that takes the current state and returns array of objects rescribing the things to draw.

### More of the input object

The input object has one property, `mouse`, which holds the `x` an `y` positions of the mouseand a function `pressed` and `just_pressed` which both take one symbols: the name on the input and retrun a boolean telling if the input is pressed of just_pressed. These functions currently don't check if the input name is valid. For example `(inputs.pressed :a)` will tell if the button a is currently pressed.

## (Server.sprite x y path)

Builds a struct that describes a sprite to draw at position x and y and whose image is in path.