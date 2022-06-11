# Welcome to the BASIC++ wiki!

compilerinstructions.txt is obsolete!
# The Extensions
**.bpp** is the basic++ code extension\
**.bas** is the basic v2 code output of the compiler

# ///;[integer] - Line skip
defines the number of lines to skip (lines are always in steps of 10)

## Example:
### Source
`print "a"`<br>
`///;10`<br>
`print "b"`
### Compiled
`10 print "a"`<br>
`110 print "b"`

# rem [string] - Comment
comments get automatically removed (unless the **-kc** flag is used)

# ///,[name]=[value] - Constant definition
Allows you to define a constant in the code

## Example:
### Source
`///,hw="hello world"`<br>
`///,p1="This is`<br>
`///,p2= a test"`<br>
`rem use ///<name>/// to replace the text with the value`<br>
`print ///hw///`<br>
`print ///p1//////p2///`<br>
### Compiled
`10 print "hello world"`<br>
`20 print "This is a test"`

# ///.[name] - GOTO Pointer
Defines a goto pointer, that allows you to dynamically jump around

## Example:
### Source
`///.a`<br>
`print "a"`<br>
`goto a`<br>
`print "b"`
### Compiled
`10 print "a"`<br>
`20 goto 10`<br>
`30 print "b"`

# ///{[name]<br>[code]<br>}/// - Function
Tired of repetitive tasks?
Use the functions to paste a specific code over and over
(Function arguments coming in R4)

## Example:
### Source
`///,constant="constant content"`\

`///{helloworld`\
`print "hello world"`\
`}///`\
\
`///{constinfunc`\
`print ///constant///`\
`}///`\
\
\
`rem to use a function, just use it the same way you would use a constant`\
`///helloworld///`\
`///constinfunc///`
### Compiled
`10 print "hello world"`\
`20 print "constant content"`

# ///[name]/// - Use functions/constants
Use a defined function or constant.

# ///FLAGS:[flag] [flag] ... - In-file Flags
This is a special command, it only works if it is in the FIRST line of a file.bas\
It allows you to define flags for that program ignoring the command line ones\
(This command is not mandatory, in case this line is not found, the compiler will use the console args)\
Putting this command anywhere else in the file, will result in it getting removed.

## Example:
### Source
`///FLAGS:-r -kc`\
\
`///,teststring="This is just a test for flags"`\
`rem this comment should stay`\
`print ///teststring///`\
`rem and here there should be a run`
### Compiled
`10 rem this comment should stay`\
`20 print "This is just a test for flags"`\
`30 rem and here there should be a run`\
`run`

# More on: Flags
for optimization purposes, by default, the ///. will not be replaced by a rem, BUT this makes stuff like this:\
`///.a`\
`///;10`\
`print "a"`\
`goto a`\
\
give an error because line 10 does not exist.\
\
you can, of course, change this!\
just run the compiler with the -ur flag!\
`C64Compiler.exe/.py file.bas [-ur or --userem]`\
\
if you wish to automatically put in a newline instead of the :, then use the flag -rmc\
`C64Compiler.exe/.py file.bas [-rmc or --removecolon]`\
(not recommended)\
\
if you wish to keep comments in your code, use the flag -kc\
`C64Compiler.exe/.py file.bas [-kc or --keepcomments]`\
\
if you wish to add the run at the end of your code, use the flag -r\
`C64Compiler.exe/.py file.bas [-r or --run]`\
\
if you dont want the compiler to halt at the end, use the flag -ne\
`C64Compiler.exe/.py file.bas [-ne or --noerrors]`

# More on: Special Uses
## Special Use: Constant
the constant, is actually just a piece of text that gets replaced and you can use some tricks\
`///,win=print "you win"`\
`///,lose=print "you lose"`\
`///,checkwin=if w%=0 then`\
`///,checklose=if w%=1 then`\
`///,randbit=int(rnd(1)*2)`\
\
`w%=///randbit///`\
`///checkwin/// ///win///`\
`///checklose/// ///lose///`\
\
COMPILER RESULT:\
`10 w%=int(rnd(1)*2)`\
`20 if w%=0 then print "you win"`\
`30 if w%=1 then print "you lose"`