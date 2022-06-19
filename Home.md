# Welcome to the BASIC++ wiki!

compilerinstructions.txt is obsolete!
_____
### Use the [Basic++ Interactive Wiki](https://ago061.github.io/BASICPP/) for a retro experience!
_____
# The Extensions - Since R3
**.bpp** is the basic++ code extension\
**.bas** is the basic v2 code output of the compiler

# ///;[integer] - Line skip - Since R1
defines the number of lines to skip (lines are always in steps of 10)

## Example:
### Source
```
print "a"
///;10
print "b"
```
### Compiled
```
10 print "a"
110 print "b"
```

# rem [string] - Comment - Since R1
comments get automatically removed (unless the **-kc** flag is used)

# ///,[name]=[value] - Constant definition - Since R1
Allows you to define a constant in the code

## Example:
### Source
```
///,hw="hello world"
///,p1="This is
///,p2= a test"
rem use ///<name>/// to replace the text with the value
print ///hw///
print ///p1//////p2///
```
### Compiled
```
10 print "hello world"
20 print "This is a test"
```
# ///.[name] - GOTO Pointer - Since R1
Defines a goto pointer, that allows you to dynamically jump around

## Example:
### Source
```
///.a
print "a"
goto a
print "b"
```
### Compiled
```
10 print "a"
20 goto 10
30 print "b"
```
# ///{[name]<br>[code]<br>}/// - Function - Since R1
Tired of repetitive tasks?
Use the functions to paste a specific code over and over
(Function arguments coming soon)\
Functions are multiline

## Example:
### Source
```
///,constant="constant content"

///{helloworld
print "hello world"
}///

///{constinfunc
print ///constant///
}///


rem to use a function, just use it the same way you would use a constant
///helloworld///
///constinfunc///
```
### Compiled
```
10 print "hello world"
20 print "constant content"
```

# ///[name]/// - Use functions/constants - Since R1
Use a defined function or constant.

# ///FLAGS:[flag] [flag] ... - In-file Flags - Since R3
This is a special command, it only works if it is in the FIRST line of a file.bpp\
It allows you to define flags for that program ignoring the command line ones\
(This command is not mandatory, in case this line is not found, the compiler will use the console args)\
Putting this command anywhere else in the file, will result in it getting removed.\
\
**WARNING! IF YOU ARE USING R3, PLEASE DO NOT USE THIS!**\
**R3 HAD A BUG WHERE THE CODE WOULD COUNT THE FLAG LINE BUT NOT DISPLAY IT, MAKING GOTOs JUMP TO THE WRONG LINES**\

## Example:
### Source
```
///FLAGS:-r -kc

///,teststring="This is just a test for flags"
rem this comment should stay
print ///teststring///
rem and here there should be a run
```
### Compiled
```
10 rem this comment should stay
20 print "This is just a test for flags"
30 rem and here there should be a run
run
```

# Predefined constants - Since R4
There are some predefined constants that allow the user to speed up the development process and make it easier to make code.\
_*Every name must be between two ///_\
_The format of the lines below is [name]:[real value]_
```
-------Colors-------
black:0 - Since R4
white:1 - Since R4
red:2 - Since R4
cyan:3 - Since R4
purple:4 - Since R4
green:5 - Since R4
blue:6 - Since R4
yellow:7 - Since R4
orange:8 - Since R4
brown:9 - Since R4
lightred:10 - Since R4
darkgray:11 - Since R4
gray:12 - Since R4
lightgreen:13 - Since R4
lightblue:14 - Since R4
lightgray:15 - Since R4
-------RAM Addresses-------
txtcolor:646 - Since R4
framecolor:53280 - Since R4
bgcolor:53281 - Since R4
charmemory:1024 - Since R4
colormemory:55296 - Since R4
-------Useful Shortcuts-------
clear:print chr$(147) - Since R4
```
## Example:
### Source
```
///clear///
poke ///bgcolor///,///black///
poke ///framecolor///,///white///
poke ///txtcolor///,///white///
print "hello world"
```
### Compiled
```
10 print chr$(147)
20 poke 53281,0
30 poke 53280,1
40 poke 646,1
50 print "hello world"
```
# More on: Flags
for optimization purposes, by default, the ///. will not be replaced by a rem, BUT this makes stuff like this:\
```
///.a
///;10
print "a"
goto a
```
\
give an error because line 10 does not exist.\
\
you can, of course, change this!\
just run the compiler with the -ur flag!\
`C64Compiler.exe/.py file.bpp [-ur or --userem]` - Since R1
\
if you wish to automatically put in a newline instead of the :, then use the flag -rmc\
`C64Compiler.exe/.py file.bpp [-rmc or --removecolon]` - Since R1
(not recommended)
\
if you wish to keep comments in your code, use the flag -kc\
`C64Compiler.exe/.py file.bpp [-kc or --keepcomments]` - Since R1
\
if you wish to add the run at the end of your code, use the flag -r\
`C64Compiler.exe/.py file.bpp [-r or --run]` - Since R2
\
if you dont want the compiler to halt at the end, use the flag -ne\
`C64Compiler.exe/.py file.bpp [-ne or --noerrors]` - Since R2

# More on: Special Uses
## Special Use: Constant
the constant, is actually just a piece of text that gets replaced and you can use some tricks
```
///,win=print "you win"
///,lose=print "you lose"
///,checkwin=if w%=0 then
///,checklose=if w%=1 then
///,randbit=int(rnd(1)*2)

w%=///randbit///
///checkwin/// ///win///
///checklose/// ///lose///
```
COMPILER RESULT:
```
10 w%=int(rnd(1)*2)
20 if w%=0 then print "you win"
30 if w%=1 then print "you lose"
```