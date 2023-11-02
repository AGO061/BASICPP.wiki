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