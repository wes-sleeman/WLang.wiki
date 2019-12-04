Loops allow the same block of code to be run multiple times. A W loop is indicated by the keyword `Repeat`. `Repeat` tells the W compiler that the following code block should be executed repeatedly, hence the name. After `Repeat` can be (but doesn't have to be) a number of times to repeat. If no _iteration limit_ (number of times to repeat) is supplied, the block will repeat forever in an _infinite loop_. After the iteration limit (or `Repeat` if declaring an infinite loop) comes a block of code in square brackets, just like a conditional. This code can contain the keyword `Escape` to jump back out of the loop, roughly analogous to the statement `break;` in C-style languages. Inside the loop, there is a special _iteration counter_ pseudo-variable that contains the current iteration number. The iteration counter is represented by the hash/pound/sharp/crunch/number/etc symbol `#`. For example: in a loop defined by `Repeat 5 [ ... ]`, the `#` will be 0 the first time through, 1 the second time, 2 the third time, all the way through to 4 the fifth time.  
The following code prints the numbers zero to ten and their squares.

## Code  
```
REF 'IO', 'Math' FROM 'Runtime'

Repeat 11
[
    Type(#, " squared is ", Pow(#, 2))
]
```  

## Observations  
* Notice that `Type` is here being passed three arguments. Type can accept any number of items.  
* The Pow function truncates all non-integer powers.  
* The iteration counter (`#`) will always be for the innermost loop in a nested loop structure. Store it in a variable if you need it in a nested loop.  

## Code Breakdown  
`REF 'IO', 'Math' FROM 'Runtime'`: Imports IO for `Type` and Math for `Pow`.  
`Repeat 11`: Makes a loop that runs 11 times (from 0 to 10).  
`[`: Opens the loop block.  
`Type(#, " squared is ", Pow(#, 2))`: Writes the current iteration number and its square.  
`]`: Closes the loop block.  

---  
Prev: [Conditionals](https://github.com/wessupermare/WCompiler/wiki/Conditionals)  
Next: [Projections](https://github.com/wessupermare/WCompiler/wiki/Projections)    