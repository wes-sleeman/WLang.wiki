# Read([filename, ...])  
> Reads the contents of files. If no filename is provided, returns one line from STDIN.  
---  

## Example  
```
REF 'IO' FROM 'Runtime'
Type("Enter '5' followed by enter.")
If Read() = '5' [ Type("Success!") ]
```  

---  
* [Runtime](https://github.com/wessupermare/WCompiler/wiki/Runtime)  
    * [Runtime.IO](https://github.com/wessupermare/WCompiler/wiki/Runtime.IO)  
        * [CurDir](https://github.com/wessupermare/WCompiler/wiki/Runtime.IO.CurDir)  
        * [Delete](https://github.com/wessupermare/WCompiler/wiki/Runtime.IO.Delete)  
        * [DirContents](https://github.com/wessupermare/WCompiler/wiki/Runtime.IO.DirContents)  
        * [FileExists](https://github.com/wessupermare/WCompiler/wiki/Runtime.IO.FileExists)  
        * [Read](https://github.com/wessupermare/WCompiler/wiki/Runtime.IO.Read)  
        * [Save](https://github.com/wessupermare/WCompiler/wiki/Runtime.IO.Save)  
        * [Type](https://github.com/wessupermare/WCompiler/wiki/Runtime.IO.Type)  