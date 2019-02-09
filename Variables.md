Prev: [Hello, World!](https://github.com/wessupermare/WCompiler/wiki/Hello,-World!)  
---  

Variables are used for storing information. Maintaining state is crucial to building a useful program. This program will print a customised greeting message.  

## Code  
```
REF 'IO' FROM 'Runtime'

Item name = "Programmer"
Type("Hello ", name)
```  

## Observations  
* The keyword `Item` is used to declare variables. You _must_ declare variables before they can be used.  
* The value of a declared variable is not automatically assigned a value. Assign to the variable before using it.  
* The comma separating the arguments to the `Type` function is optional.  
* String literals can be made with either single or double quotes. Double quotes are usually preferred except in `REF` statements.  

## Code Breakdown  
`REF 'IO' FROM 'Runtime'`: References the IO module from the runtime for the `Type` function.  
`Item name = "Programmer"`: Declares a variable named `name` and sets it to the string `Programmer`.  
`Type("Hello ", name)`: Types `Hello ` followed by the contents of the variable `name`. Note the space after `Hello` inside the quotes.  

---  

Next: [Collections](https://github.com/wessupermare/WCompiler/wiki/Collections)  