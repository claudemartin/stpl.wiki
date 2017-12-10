First idea:

We use  Zermelo–Fraenkel (ZF) set theory for natural numbers. Those can be instructions or values for a [virtual machine](/Runtime).

But we also use a similar system, which can be distinguished, for the order of the instructions. 

So each member of the program contains only two elements and they represent a pair of _line number_ and _value_.

The values are defined recursively:
ZF is simply this: 0 = {}; S<sub>1</sub>(n) = n ∪ {n}   
The other could be: 2 = {{{}}}; S<sub>2</sub>(n) = {n} 

And the predecessor (n > 0, n > 1, respectively) :  
P<sub>1</sub>(n) = n \ max(n) // max :  member with highest cardinality  
P<sub>2</sub>(n) = x : x ∈ n  

Then only 0 and 1 would be the same. Each ZF value would be or contain the empty set. Without the empty set it's just for ordering (_line number_).

`ZF = { {}, {{}}, {{}, {{}}}, {{}, {{}}, {{}, {{}}}} ... }`  
`LN = { {{{}}}, {{{{}}}}, {{{{{}}}}}, ... }`   
`CD = { { ln, zf } : ln ∈ LN; zf ∈ ZF }`   
`PG = { t : t ∈ ℙ(C); 0 < |t| < ∞ }`    

`CD` is the infinite set of all possible tuples. The virtual machine can load any element of `PG`, which is a non-empty, finite set of tuples. However, it is not guaranteed that the code can be executed. The grammar is easy, as it's just some instruction set.

The parser doesn't care what brackets are used. `([{<«〈⦅⟬` are all the same. Anything else is just a comment (including commas, letters and whitespace).

Example code:   
`{ [((())) , ((), (()), ((), (()))) ] , [ (((()))) , ((), (()), ((), (())), ((), (()), ((), (())))) ] }`

This would simply load `3, 4` as the program. `3` could be an instruction and `4` could be the argument. 