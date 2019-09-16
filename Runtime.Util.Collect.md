# Collect(Data, ...)  
> Forms a collection from the provided data.  
---  

## Example  
```
REF 'Util' FROM 'Runtime'
Item x = Collect("one", "two", "three") ? x is a collection containing "one", "two", and "three"
```  

Developer note: please use the alias `C()` wherever it improves readability.  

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