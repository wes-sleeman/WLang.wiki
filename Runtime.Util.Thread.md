# Thread(separator, data, ...)  
> Forms a string by delimiting the data with the provided separator.  
---  

## Example  
```
REF 'Util' FROM 'Runtime'
Item x = Thread(", " Collect("one", "two", "three")) ? x = "one, two, three"
Item y = Thread(", " Collect("one", Collect("two", "three"))) ? y = "one, two, three"
```  

## Notes  
* The thread function will automatically flatten any collections including a single string.
* Collections of strings are exempt from this.

---  

* [Runtime](https://github.com/wessupermare/WCompiler/wiki/Runtime)  
    * [Runtime.Util](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util)  
        * [Exit](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Exit)  
        * [Collect](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Collect)  
        * [Dedup](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Dedup)  
        * [System](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.System)  
        * [Split](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Split)  
        * [Thread](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Thread)  