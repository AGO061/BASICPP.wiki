# Predefined constants - Since R4
There are some predefined constants that allow the user to speed up the development process and make it easier to make code.\
_*Every name must be between two ///_\
_The format of the lines below is [name]:[real value]_
```js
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
-------In R5 print is ?-------
clear:print chr$(147) - Since R4
run:print chr$(131) - Since R5 Beta
lower:print chr$(14) - Since R5 Beta
upper:print chr$(142) - Since R5 Beta
```
## Example:
### Source
```basic
///clear///
poke ///bgcolor///,///black///
poke ///framecolor///,///white///
poke ///txtcolor///,///white///
print "hello world"
```
### Compiled
```basic
10 print chr$(147)
20 poke 53281,0
30 poke 53280,1
40 poke 646,1
50 print "hello world"
```