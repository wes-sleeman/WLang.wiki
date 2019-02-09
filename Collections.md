W doesn't distinguish between variable types. Numbers, text, and everything else are stored the same way and can be used interchangably. One of the most powerful usages of this is collections. A collection is anything that can be indexed. In plain English, it's a group with a shared name. To get at the items within the group we _index_ it. An index is simply a number that points to a specific item within the collection. Indexes start at zero and count up.  

## Code
```
REF 'IO', 'Util' FROM 'Runtime'

Item collection = Collect("one", "two", "three")
collection = collection.Concat("four")
Type(Thread(", " collection))
```  

## Observations  
* The `Collect` function builds a collection from whatever you give it.  
* Strings are a form of collection (a group of characters), so calling `.Concat` on a string will simply add to the end of it.  
* `Collect` can build collections of collections (like the strings above).  
* `Thread` takes two arguments, a separator and a collection. It forms a string by taking each object and delimiting them with the provided separator.  

## Code Breakdown
`REF 'IO', 'Util' FROM 'Runtime'`: References IO for `Type` and Util for `Collect` and `Thread`. `Concat` is built-in to the compiler.  
`Item collection = Collect("one", "two", "three")`: Makes a collection from `one`, `two`, and `three` and stores it in a variable called `collection`.  
`collection = collection.Concat("four")`: Appends `four` to the end of `collection`.  
`Type(Thread(", " collection))`: `Thread` here is used to put a `, ` (note the space) between each item in `collection`.  