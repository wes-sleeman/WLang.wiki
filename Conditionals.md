Conditionals (also called _if statements_) are what allow a program to make decisions. In W, a conditional has three or four components:  
1. The keyword `If`  
1. A condition (anything that evaluates to True or False)  
1. A block of code wrapped in square brackets that is run if the condition is True  
1. An optional second block of code wrapped in square brackets that is run if the condition is False  
The following code is taken directly from the tests used to check each release of the W Compiler before distribution.

## Code  
```
REF 'IO' FROM 'Runtime'

Type("Enter '5' followed by enter.")

If Read() = '5'
[
	Type("Success!")
]
[
	Type("Fail! Did you type the correct data?")
]
```  

## Observations
* Note the lack of an `else` or similar keyword separating the two blocks. W doesn't need one.  
* The function `Read()` pulls a full line of text from the console, so it waits for the user to press enter.  
* The `'5'` is used as a string literal, but simply the numeral `5` would work as well. _W completely lacks a type system_.  
* While W is whitespace-agnostic, recommended style is to put the square brackets on their own line indented to match the _enclosing_ (not the _enclosed_) block. The inner block is indented one tab further.  

## Code Breakdown  
`REF 'IO' FROM 'Runtime'`: References IO for the `Type` function.  
`Type("Enter '5' followed by enter.")`: Prompts the user for a response.  
`If Read() = '5'`: Reads a line from the console and compares it to five.  
`[`: If they're equal...  
`	Type("Success!")`: Inform the user of success.  
`]`: Ends the if's 'True' block.  
`[`: If the input wasn't five...  
`	Type("Fail! Did you enter the correct data?")`: Inform the user of failure.  
`]`: End the if's 'False' block.  

---  

Prev: [Command Line Arguments](https://github.com/wessupermare/WCompiler/wiki/Command-Line-Arguments)  
Next: [Loops](https://github.com/wessupermare/WCompiler/wiki/Loops)  