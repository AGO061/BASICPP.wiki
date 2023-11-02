# ///;[integer] - Since R1
defines the number of lines to skip (lines are always in steps of 10)

## Example:
### Source
```basic
print "a"
///;10
print "b"
```
### Compiled
```basic
10 print "a"
110 print "b"
```