# Overview
Pota is a [fungeoidal](https://esolangs.org/wiki/Fungeoid) programming language, largely inspired by [Befunge](https://esolangs.org/wiki/Befunge).  
### Features
- **Two-dimensional**: Pota code is a two-dimensional character grid, where each character represents an instruction; instructions are executed by the Pointer as it moves in the corresponding cells. The code is not executed linearly, as the direction of the Pointer can be changed by Arrows and Mirrors.
- **Toroidal**: the grid is topologically equivalent to a torus, meaning that the Pointer will wrap around when it reaches the (horizontal or vertical) end of the code.
- **Stack(s)-based**: each Pointer comes with its own stack to store and retrieve data; new stacks can be created and old stacks merged as needed.
- **String-based**: instructions are strings, numbers are strings, strings are strings! There is no need to convert between data types when all you can deal with is a string.
- **Reflective**: strings of arbitrary Pota code can be executed from inside the program itself, thanks to the `` ` `` (Exec) instruction.
- **Self-modifying**: a Pota program can read and modify its own code thanks to the `p` (Put) and `g` (Get) instructions.
