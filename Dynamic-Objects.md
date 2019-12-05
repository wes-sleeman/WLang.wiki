Since version 2.1.0, W has supported basic dynamic objects. Objects can have multiple properties which can be accessed with non-numeric indexers.  

## Code  
```
REF 'IO', 'Class' FROM 'Runtime'

Item obj = Dynamic()
Prop(obj, "Test", "Hello, World!")

Type(obj.Test)
```  

## Observations  
* The `Prop()` function has a shorthand, `P()`.  
* Writing over an existing property replaces it.  
* Not providing a third argument to `Prop()` leaves the property uninitialized.  

## Code Breakdown  
`REF 'IO', 'Class' FROM 'Runtime'`: Imports IO for `Type` and Class for `Dynamic` and `Prop`.  
`Item obj = Dynamic()`: Generates a dynamic object and assigns it to new variable `obj`.  
`Prop(obj, "Test", "Hello, World!")`: Assign string `Hello, World!` to `obj.Test`.  
`Type(obj.Test)`: Prints `Hello, World!` to the screen.  

---  
Prev: [Projections](https://github.com/wessupermare/WLang/wiki/Projections)  