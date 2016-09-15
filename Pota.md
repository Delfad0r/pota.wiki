# Overview

Pota is a [fungeoidal](https://esolangs.org/wiki/Fungeoid) programming language, largely inspired by [Befunge](https://esolangs.org/wiki/Befunge).

## Features
- **Two-dimensional**: Pota code is a two-dimensional character grid, where each character represents an instruction; instructions are executed by the Pointer as it moves in the corresponding cells. The code is not executed linearly, as the direction of the Pointer can be changed by Arrows and Mirrors.
- **Toroidal**: the grid is topologically equivalent to a torus, meaning that the Pointer will wrap around when it reaches the (horizontal or vertical) end of the code.
- **Stack(s)-based**: each Pointer comes with its own stack to store and retrieve data; new stacks can be created and old stacks merged as needed.
- **String-based**: instructions are strings, numbers are strings, strings are strings! There is no need to convert between data types when all you can deal with is a string.
- **Reflective**: strings of arbitrary Pota code can be executed from inside the program itself, thanks to the `` ` `` (Exec) instruction.
- **Self-modifying**: a Pota program can read and modify its own code thanks to the `p` (Put) and `g` (Get) instructions.
- **Fake multi-threading**: more Pointers can be spawned with the `&` (spawn) instruction, but their actions are performed sequentially, so that there is no performance improvement.


# The Language

## Code
Pota files have the extension `.pota`.  
Pota code is a 2D potentially infinite grid, where each cell stores a character; empty cells act as if they contained an empty space. Cells are referenced to with pairs of coordinates `(x, y)` where `x` stands for "character" and `y` stands for "line". `x` and `y` are both 0&#x2011;indexed; `(0, 0)` is the top&#x2011;left cell. Note that if the first line begins with `#!` it is ignored by the interpreter in order to allow shebang&#x2011;ed scripts; in this case the second line has index 0 instead of the first.  
When the program starts, all the cells contain at most one character, but nothing stops them from storing strings of arbitrary length later in the execution: in Pota, characters are just strings of length 1, and the code can be modified at runtime. So, in general, a cell contains a string of 0 or more characters. Note that an empty cell and a cell storing an empty string are different things: the former is a cell whose value was not specified in the code, and thus defaults to containing an empty space (" "), while the latter *does* store an empty string ("").
