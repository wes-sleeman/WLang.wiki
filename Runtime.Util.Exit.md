# Exit([ReturnCode])  
> Terminates the application with the provided return code.  
---  

## Example  
```
REF 'Util' FROM 'Runtime'
Exit(0)
```  

## Notes  
* This will terminate the running application even if called from a library.  
* Returns with zero if no code is provided.  

---  

* [Runtime](https://github.com/wessupermare/WCompiler/wiki/Runtime)  
    * [Runtime.Util](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util)  
        * [Exit](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Exit)  
        * [Collect](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Collect)  
        * [Dedup](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Dedup)  
        * [System](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.System)  
        * [Split](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Split)  
        * [Thread](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util.Thread)  