# System(Command, […])  
> Executes the provided command(s) using the default system shell.  
---  

## Example  
```
REF 'Util' FROM 'Runtime'
Item x = System("echo Hello!") ? x = "Hello!"
Item x = System("echo Hello", "echo World!") ? x = C("Hello", "World!")
```  

---  

* [Runtime](https://github.com/wessupermare/WCompiler/wiki/Runtime)  
    * [Runtime.Util](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util)  
        * [Exit](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Exit)  
        * [Collect](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Collect)  
        * [Dedup](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Dedup)  
        * [System](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.System)  
        * [Split](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Split)  
        * [Thread](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Thread)  