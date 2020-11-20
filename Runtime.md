The W standard runtime (`Runtime.dll`) is included with the W compiler.  

The W compiler lacks any true built-in functions, so those are delegated to libraries. Many commonly used functions are grouped together into modules which are then packed into the runtime. All libraries used by the W compiler are dynamically linked, so either store the dll's with the exe or use a tool like [ILMerge](https://github.com/dotnet/ILMerge) (which is how the runtime is made) to combine them.  

## Modules

* [Runtime.Class](https://github.com/wessupermare/WCompiler/wiki/Runtime.Class)  
* [Runtime.Crypto](https://github.com/wessupermare/WCompiler/wiki/Runtime.Crypto)  
* [Runtime.IO](https://github.com/wessupermare/WCompiler/wiki/Runtime.IO)  
* [Runtime.Math](https://github.com/wessupermare/WCompiler/wiki/Runtime.Math)  
* [Runtime.Net](https://github.com/wessupermare/WCompiler/wiki/Runtime.Net)  
* [Runtime.Util](https://github.com/wessupermare/WCompiler/wiki/Runtime.Util)  