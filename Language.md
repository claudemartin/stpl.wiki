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

There might be a set of sets that are not part of ZF or LN and therefore can be used for the commands (we only need 8 or so). But this still needs to be worked out.

`CD` is the infinite set of all possible tuples. The virtual machine can load any element of `PG`, which is a non-empty, finite set of tuples. However, it is not guaranteed that the code can be executed. The grammar is easy, as it's just some instruction set.

The parser doesn't care what brackets are used. `([{<«〈⦅⟬` are all the same. Anything else is just a comment (including commas, letters and whitespace).

Example code:   
`{ [((())) , ((), (()), ((), (()))) ] , [ (((()))) , ((), (()), ((), (())), ((), (()), ((), (())))) ] }`

This would simply load `3, 4` as the program. `3` could be an instruction and `4` could be the argument. 

However, the code would be exponentially larger for higher values. You'd need 6.6 Terabytes for the value 42.
And that would be a minimized notation that looks like this:  
`{∅{∅}{∅{∅}}{∅{∅}{∅{∅}}}{∅{∅}{∅{∅}}{∅{∅}{∅{∅}}}}{∅{…`

However, the implementation can just use an integer field and does not actually need to create that set. 
And we don't need to allow literals in the language, do be Turing complete.

Text editors usually begin counting at "line 1" (there's no line 0). But we must start at line 2 (see above), so the first one is ignored (can be used for comments or [!#](https://en.wikipedia.org/wiki/Shebang_(Unix))).  
Then the line number is simply the index of the instruction or value of the code.
There might be names for the instructions, so you don't need to write a number. This looks more like assembly now.

Commands are just written as sets (instruction set still needs to be defined) and all other text is ignored.
```
1: #!/bin/stpl
2: [[] [[]] [[[]]]] this could increment the value
3: [[] [[[]]] [[[[]]]]] this could start a loop
4: [[[]] [[[]]] [[[[]]]]] this could read a character
```

2 is `{{{}}}` for the index of the first instruction, which might be `{{},{{}}}`. So with only that line we'd have the program `[({{{}}},{{},{{}}})]`. Then more such tuples are read until the program is ready to run.