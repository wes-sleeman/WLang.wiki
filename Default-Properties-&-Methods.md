The W language has a small number of properties and methods baked into the language, catalogued below.  

## Properties  
### Num  
Returns the number of items in a collection. If called on something that isn't a collection, returns `1` if initialised, otherwise `0`.  

### Pos  
Called like `collection.Pos("Hello!")`. The example will return the index of `"Hello!"` within variable `collection`. If the item isn't found, `Pos` returns a negative number.  

### Concat  
If called on a collection, appends the provided item to the end of the collection. If called on an uninitialised variable, returns a collection consisting only of the provided item. If called on a non-collection value, makes a collection of the value and the provided item.  

## Methods  
### Defined()  
`Defined(<identifier>)` is very simple, if `<identifier>` exists in the current scope, `Defined` returns `True`, else it returns `False`.  