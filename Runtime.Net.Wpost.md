# Wpost([url], [data], ...)  
> POSTs data to the specified URL.
---  

## Example  
```
REF 'IO', 'Net' FROM 'Runtime'
Wpost("http://www.myapi.com/api/myurl/", Collect("This", "Is", "Some", "Data"))
```  

---  
* [Runtime](https://github.com/wessupermare/WCompiler/wiki/Runtime)  
    * [Runtime.Net](https://github.com/wessupermare/WCompiler/wiki/Runtime.Net)  
        * [Wget](https://github.com/wessupermare/WCompiler/wiki/Runtime.Net.Wget) 
        * [Wpost](https://github.com/wessupermare/WCompiler/wiki/Runtime.Net.Wpost) 