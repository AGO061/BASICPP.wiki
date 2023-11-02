# ///{[name]<br>[code]<br>}/// - Since R1
Tired of repetitive tasks?
Use the functions to paste a specific code over and over
(Function arguments coming soon)\
Functions are like **multiline constants**

## Example:
### Source
```basic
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
```basic
10 print "hello world"
20 print "constant content"
```