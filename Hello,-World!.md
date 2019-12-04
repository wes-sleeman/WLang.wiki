The "_Hello, World!_" program is classically used as an introduction to a programming language. This program will display the `Hello, World!` on the screen.  

## Code
```
REF 'IO' FROM 'Runtime'

Type("Hello, World!")
```

## Instructions
1. Create a new file called `HelloWorld.w` in your favorite text editor.  
1. Copy the code sample above into the file.
1. Open a command prompt window and navigate to the folder the `HelloWorld.w` file is in.  
1. Type `W HelloWorld.w` to compile and run the program.
    * On Linux, use `W /norun HelloWorld.w && dotnet HelloWorld.dll` to avoid errors.

## Observations
* While W isn't case sensitive, it's still good to practice typing things in an easily-readable format. Try to copy the code exactly.  
* When you compile a W source file (`HelloWorld.w` in this case) two new files are created:  
    * An exe file with the same name as the source file: This is the compiled 'binary' file that the machine can execute.  
    * `Runtime.dll`: This file contains useful functions like `Type()`.  

## Code Breakdown
`REF 'IO' FROM 'Runtime'`: `REF` commands tell the compiler and runtime engine where to look for functions. In this case, we will be referencing the input/output (IO) function `Type`, so we need to hook in the IO module from the runtime.  
`Type("Hello, World!")`: `Type` is a function in the runtime's IO module that prints data to the screen.  

---  

Next: [Variables](https://github.com/wessupermare/WCompiler/wiki/Variables)  