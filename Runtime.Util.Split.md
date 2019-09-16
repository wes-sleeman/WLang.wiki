# Split(Content, [Delimiter, …])  
> Splits the provided content with the delimiters (if provided) or whitespace.
---  

## Example  
```
REF 'Util' FROM 'Runtime'
Item x = Split("Hello, world!") ? x is a collection containing "Hello," and "world!"
Item x = Split("Hello, world! This one is a bit longer.", ",", "!") ? x is a collection containing "Hello", " world", and " This one is a bit longer."
```  

---  

* [Runtime](https://github.com/wessupermare/WCompiler/wiki/Runtime)  
    * [Runtime.IO](https://github.com/wessupermare/WCompiler/wiki/Runtime.IO)  
    * [Runtime.Math](https://github.com/wessupermare/WCompiler/wiki/Runtime.Math)  
    * [Runtime.Util](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util)  
        * [Exit](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Exit)  
        * [Collect](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Collect)  
        * [Dedup](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Dedup)  
        * [Split](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Split)  
        * [Thread](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Thread)  