# ///,[name]=[value] - Definition - Since R1
Allows you to define a line of text that can be reused in the code
# ///[name]/// - Usage - Since R1
Allows you overwrite the constant name with the value that was defined

## Example:
### Source
```basic
///,hw="hello world"
///,p1="This is
///,p2= a test"
rem this is an example of how you can use these
print ///hw///
print ///p1//////p2///
```
### Compiled
```basic
10 print "hello world"
20 print "This is a test"
```