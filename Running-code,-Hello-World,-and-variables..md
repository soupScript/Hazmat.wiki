# **Running code, Hello World, and variables.**

_Running code_

Make a directory and insert hazrunner.py into the directory. You can do this or just have only one copy of hazrunner, but you will need to know all the file that you're trying to run's location.
Open the runner and type in 'hazr -r', you type help for other commands, but only hazr -r and other mandatory commands will be listed in the docs. You will then be prompted to give either a path or a filename depending on whether the runner is in the same directory as the file being run.

_Hello world_

To indicate you are using a function, you must use the key character '#'. Then type the function name. To output something into the terminal, you must use the command println(), then enter the arguments. The full command would look like:


`#println("Hello World");`


As of hazmat 0.13, you cannot skip to arguments, such as inputting bools for the flush parameter or strings for end parameter, but these will be added in hazmat 0.2. Also note you can use the #print function to print a singular line.

_Variables variables variables variables!!!11!!!_

To initialise a variable use the key ! and then the variable name, whitespace is (I think) automatically stripped, and if it is not i will add that in hazmat 0.2. After an = sign, give the value and then a semicolon.


Example:

`!myVar="Hello World";`

Variable rules:

*No sPeCiAl cHaRaCtErS!!1111*
Some special chars _might_ be allowed but probably not, as the interpreter relies on indexing to find endpoints, and those endpoints are usually special chars.
