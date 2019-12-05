One of W's defining features is its focus on collections. Often times, something needs to be done to each item in a collection. Take the example of printing the first five squares (0, 1, 2, 9, 16). There are two main ways to accomplish this. The first way is to loop five times, adding the values to a collection at each iteration. The second way is using a _collection projection_. Projections take a collection of items and projects each of them into a new form, hence the name. Projections start with `<[` followed by a collection to project. Next is an arrow (`=>`) to signal the beginning of the projection. Last is an expression to apply to each item in the collection, followed by a `]>`. The current item being projected is referred to as the 'parent variable', denoted with `$`. The code below prints the first five squares using a collection projection.  

## Code  
```
REF 'IO', 'Util', 'Math' FROM 'Runtime'

Type(Thread(", " <[ Collect(0, 1, 2, 3, 4) => Pow($, 2) ]>))
```  

## Observations  
* Thread takes a collection as its second argument, this proves that projections output a normal collection.  
* Projections are eagerly evaluated.  

## Code Breakdown  
`REF 'IO', 'Util', 'Math' FROM 'Runtime'`: Imports IO for `Type`, Util for `Thread` and `Collect`, and Math for `Pow`.  
`Type(Thread(", " <[ Collect(0, 1, 2, 3, 4) => Pow($, 2) ]>))`: Collects 0 through 4, projects them through a squaring function, delimits the values with commas, and outputs it to the screen.  

---  
Prev: [Loops](https://github.com/wessupermare/WCompiler/wiki/Loops)  
Next: [Dynamic Objects](https://github.com/wessupermare/WLang/wiki/Dynamic-Objects)  