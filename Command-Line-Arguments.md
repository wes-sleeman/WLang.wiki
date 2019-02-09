Command line arguments are passed to the program through a collection variable named `args`. You don't need to initialise it, the compiler does it for you. This program will print out the last argument supplied.

## Code  
```
REF 'IO' FROM 'Runtime'
Type(Args.(Args.Num - 1))
```  

## Instructions
Make sure you compile with the `/norun` flag (i.e. `WCompiler.exe /norun Args.w`).  
Provide the command line args by putting them after the name of the binary (e.g. `Args.exe 1 2 3`)

## Observations  
* This code will err out if no arguments are supplied.  
* `.Num` gets the number of elements in a collection. Subtracting one accounts for indicies starting at 0.  
* Any indexer that isn't a single integer must be wrapped in parentheses.  

## Code Breakdown  
`REF 'IO' FROM 'Runtime'`: References IO for the `Type` function.  
`Type(Args.(Args.Num - 1))`: Prints the last argument provided.  

---  

Prev: [Collections](https://github.com/wessupermare/WCompiler/wiki/Collections)  
Next: [Conditionals](https://github.com/wessupermare/WCompiler/wiki/Conditionals)  