An admittedly loose language specification is included below. Things in angle brackets are defined somewhere (except `<Ident>`, `<IntLiteral>`, `<Property>`, etc.). Things in unmarked curly braces are optional. Curly braces marked with an asterisk imply at least zero of the item in the braces. Curly braces marked with a plus imply at least one of the item in the braces. Parentheses are used for grouping; in short: pick one.

```
Program		= {<Block>}
Block		= { <FunctionCall> | <Conditional> | <Loop> | <Declaration> | <Assignment> | <Reference> | <Func> | <Break> }*

BooleanExpr	= ( Not <BooleanExpr> | <Expr> )
Boolean		= ( True | False )
Expr		= <CompExpr> { <BoolOp> <CompExpr> }*
CompExpr	= <MathExpr> { <IntOp> <MathExpr> }*
MathExpr	= <Term> { (+ | -) <Term> }*
Term		= <SignedFactor> { (* | / | % | \) <SignedFactor> }*
SignedFactor	= { + | - } <Factor>
Factor		= (<IntLiteral> | <Ident>{.<Property>} | <FunctionCall> | Not <BooleanExpr> | (<BooleanExpr>) | <Boolean> | <Projection> )
IntOp		= ( > | >= | < | <= | = )
BoolOp		= ( And / Or / & / | )

If		= If <BooleanExpr> [ {<Block>} ] {[ {<Block>} ]}
Loop		= Repeat {<Expr>} [ {<LoopBlock>} ]
Break		= Escape

Import		= {<Reference>}
Reference	= REF (<FilePath> | <Ident> FROM <FilePath>)

Func		= {Public} Func <Ident> [ {<Block>} ]

Declaration	= Item <Ident> { = <Expr> }
Assignment	= <Ident> = <Expr>

FunctionCall	= <Ident>({<Params>})
Params		= { <Expr> | <Expr>, <Params> }

Projection	= <[ <Expr> => <BooleanExpr> ]>
```