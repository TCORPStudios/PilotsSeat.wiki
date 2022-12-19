### Commands
The core concept of Pilot's Seat is how you control the game. You enter commands into the computer, and watch the outcome. The player has zero input beyond what the computer system reports back to them.
The commands that you enter are stored in two lists:
`codeList` and `codeNumbers`.

`codeList` contains every program's name as output by the console. Whenever a program is "executed" the console prints whatever entry in `codeList` that corresponds to the selected program. To remain stylistically consistent, codes are formatted as XXX:YYYYYY, X being a program identifier, and Y being a program name.
`codeNumbers` contains every program's identifier. Whenever a program's identifier (i.e. 101) is inputted into the console, `codeNumbers` is searched for a matching entry.  Whatever index the input has, if it exists, will directly correspond with an entry in `codeList`, and that same index value will be sent to the `codeInterpreter()` function to then execute `progX()`, with `X` being the index.

**DUE TO THE SCRIPTING STRUCTURE, NEW PROGRAM ENTRIES MUST BE APPENDED TO THE END AND NOT INSERTED INTO THE MIDDLE OF THE PROGRAM LISTS.**

**Every codeList entry MUST have a corresponding codeNumbers entry, and vice versa.**

For example, let's say that `codeList` has an entry "101: STATUS" with the index `0`, and that `codeNumbers` has an entry "101" with the index `0`.
Upon typing `Input Code:101`, a search in the `codeNumbers` list shows that there is an entry that matches the input `101`, and that it has an index of `0`. It will then look in the `codeList` list at index `0`, which brings up `101: STATUS` and is then printed to the console. Using the index `0`, the script is searched for a `progX()` (X being 0, of course). If `prog0()` exists, it will be executed

Adding a program requires making a new entry in `codeList` to define what the console will print out when executed, making a new entry in `codeNumbers` to define an identifier for execution, and making a new function after `def prog10():` to define what the new program does. At the end of a new function, add `codeInput()` at the end to make sure that the new function doesn't loop.

### Planets
Different Locations are very easy to add, and aren't order specific. They will function as long as they follow a format.
The game's star system is stored in variable `locList`.
A comment from the code explains it very well.

`#Location list, each element is a list of variables. [Name(str), Distance from Sun(int), Can be landed on(0 or 1), Fuel required to land(int), Atmosphere present(0 or 1), Embarking program(str)]`

Example:
`["IGNIS", 25, 1, 30, 1, "ignis()"]` The following information can be extracted:
1. "IGNIS" is this locations name.
2. It is 25 units away from The Sun. ("The Sun" actually refers to the first entry in the index.)
3. It can be landed on.
4. It requires 30 units to land on, and 30 units to ascend.
5. There is an atmosphere present, and EVA is possible.
6. When the door is opened, the function `ignis()` is executed. (If atmosphere is 0, then this should be `codeInput()` by default.)

### Emergencies
Different emergency states are better explained by observing the code, but are basically new program entries.