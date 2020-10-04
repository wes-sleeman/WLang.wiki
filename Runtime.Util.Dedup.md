# Dedup(Data, …)  
> Deduplicates the provided data.  
---  

## Example  
```
REF 'Util' FROM 'Runtime'
Item x = Dedup(C("one", "two", "two", "three")) ? x is a collection containing "one", "two", and "three"
```  

Developer note: doesn't necessarily preserve data ordering.  

---  

* [Runtime](https://github.com/wessupermare/WCompiler/wiki/Runtime)  
    * [Runtime.Util](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util)  
        * [Exit](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Exit)  
        * [Collect](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Collect)  
        * [Dedup](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Dedup)  
        * [System](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.System)  
        * [Split](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Split)  
        * [Thread](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Thread)  