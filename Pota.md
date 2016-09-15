# Overview

Pota is a [fungeoidal](https://esolangs.org/wiki/Fungeoid) programming language, largely inspired by [Befunge](https://esolangs.org/wiki/Befunge).

## Features
- **Two-dimensional**: Pota code is a two-dimensional character grid, where each character represents an instruction; instructions are executed by the Pointer as it moves in the corresponding cells. The code is not executed linearly, as the direction of the Pointer can be changed by Arrows and Mirrors.
- **Toroidal**: the grid is topologically equivalent to a torus, meaning that the Pointer will wrap around when it reaches the (horizontal or vertical) end of the code.
- **Stack(s)-based**: each Pointer comes with its own stack to store and retrieve data; new stacks can be created and old stacks merged as needed.
- **String-based**: instructions are strings, numbers are strings, strings are strings! There is no need to convert between data types when all you can deal with is a string.
- **Reflective**: strings of arbitrary Pota code can be executed from inside the program itself, thanks to the `` ` `` (Exec) instruction.
- **Self-modifying**: a Pota program can read and modify its own code thanks to the `g` (Get) and `p` (Put) instructions.
- **Fake multi-threading**: more Pointers can be spawned with the `&` (Spawn) instruction, but their actions are performed sequentially, so that there is no actual speedup.


# The Language

## Code
Pota source files have the extension `.pota`.

Pota code is a 2D potentially infinite grid, where each cell stores a character; empty cells act as if they contained an empty space. Cells are referenced to with pairs of coordinates `(x, y)` where `x` stands for "character" and `y` stands for "line". `x` and `y` are both 0&#x2011;indexed; `(0, 0)` is the top&#x2011;left cell. Note that if the first line begins with `#!` it is ignored by the interpreter in order to allow shebang&#x2011;ed scripts; in this case the second line has index 0 instead of the first.

When the program starts, all the cells contain at most one character, but nothing stops them from storing strings of arbitrary length later in the execution: in Pota, characters are just strings of length 1, and the code can be modified at runtime. So, in general, a cell contains a string of 0 or more characters.  
Note that an empty cell and a cell storing an empty string are different things: the former is a cell whose value was not specified in the code, and thus defaults to containing an empty space `" "`, while the latter *does* store an empty string `""`.

## Pointers
Pointers are the objects that execute instructions found in the source code, and they do this by physically moving on the code itself.

The behaviour of a Pointer is determined by the following variables.
- **Id**: a unique identifier of the Pointer, used to send messages between Pointers.
- **Position**: a pair of `(x, y)` coordinates representing the location of the Pointer.
- **Direction**: one of `(1, 0)` (right), `(-1, 0)` (left), `(0, 1)` (down), `(0, -1)` (up)
- **Stacks**: a stack of stacks; it is the main storage system for the Pointer; many instructions interact in different ways with it, but only the topmost stack can be accessed; recall that the only data type in Pota is `string`, so stacks can only hold strings.
- **Messages**: a FIFO queue that collects messages sent by other Pointers (or possibly by the Pointer to itself).
- **Instructions**: a queue that stores instructions to be executed and supports insertion to both front and back and deletion from the front.

### Program Execution
The program is executed in *ticks*, or steps. During a tick, all Pointers currently alive do the following:
- if their instructions queue is empty, they move one cell in the direction they are facing; then, all the characters in the string contained in the cell the Pointer is standing in are pushed, in order, to the back of the instructions queue;
- otherwise, a single instruction is popped from the front of the instructions queue and executed.

The order in which Pointers are processed in a single tick is unspecified and may change between ticks, although it is guaranteed that all Pointers are processed exactly once per tick.  
The execution ends when there are no more Pointers alive.

### Birth, Movement, Death
When a Pointer is created, all the characters in the string contained in the cell the Pointer is standing in are pushed, in order, to the back of the instructions queue; then, the program execution goes on.  

If a Pointer is on an empty cell and sees nothing but empty cells in the cells ahead, it will eventually wrap around to the other side of the code; the exact moment when this happens is implementation&#x2011;defined, though.  
If, instead, is on the negative side of the code (either `x<0` or `y<0`), then it will immediately wrap around, without ever reading the instructions in the cell it was on.

When a Pointer executes the `;` (Die) instruction it immediately dies (stops being alive).