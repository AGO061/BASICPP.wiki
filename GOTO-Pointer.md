# ///.[name] - Since R1
Defines a goto pointer, it allows you to dynamically jump around the program after it has been compiled.

## Example:
### Source
```basic
///.a
print "a"
goto a
print "b"
```
### Compiled
```basic
10 print "a"
20 goto 10
30 print "b"
```
# ///.[name] - Since R5 Beta
Defines a goto pointer, it allows you to dynamically jump around the program after it has been compiled. You can now use it inline and if you use it on an empty line a rem will be automatically generated.

## Example:
### Source
```basic
///.a
print "a"
goto c
print "b" ///.b
goto d
goto b ///.c
///.d
```
### Compiled
```basic
10 rem pointer a
20 print "a"
30 goto 60
40 print "b" 
50 goto 70
60 goto 40 
70 rem pointer d
```