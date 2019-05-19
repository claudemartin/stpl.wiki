To run stpl code you can use a virtual machine. There will be a reference implementation (possibly written in Java and most classes should actually implement `java.util.Set` or possibly a more specific Set interface).

At least "Hello World" should not be too hard to write in stpl. There are no string literals, but the characters can be written to the heap and then there might even be an instruction to just print characters to _std out_.

## memory

### heap
Obviously, the memory is a set. And it can only contain other sets.   
But it can be used as a heap. So instead of just having a set or a tape there's an sequence of memory with addressing. 
So each value has an address. You can think of it as a sequence of tuples. Each tuple is a set, but the two values (also sets) can be distinguished.

There are two notations for values:     
Zermelo–Fraenkel = `{ {}, {{}}, {{}, {{}}}, {{}, {{}}, {{}, {{}}}} ... }`     
Nested sets = `{ {{{}}}, {{{{}}}}, {{{{{}}}}}, ... }`     

For the definition of natural numbers by Zermelo and Fraenkel (ZF) you can just read the Wikipedia page:  
https://en.wikipedia.org/wiki/Set-theoretic_definition_of_natural_numbers

The nested sets start at 2 because `{}` and `{{}}` are already in use in ZF.

The code is not loaded into the heap, so you always start with an empty set.
You can then insert a tuple like this: `(2, 5)`

So at the _first_ available address (which is 2) you have the value 5. The heap only knows about sets so it really is:  
{(2,5)} = `{([[∅]], {∅ {∅} {∅{∅}} {∅{∅}{∅{∅}}} {∅{∅}{∅{∅}}{∅{∅}{∅{∅}}}}})}`

Note that sets can grow infinitely large, so there's no limit specified. But the reference implementation will be using  long internally (signed because Java). And it's limited by the hardware on which the VM is running.   

Possible addresses: ℕ \ {0,1} = {2,3,4,5,...}  
Possible values: ℕ = {0,1,2,3,4,5,...}

Alternatively, there could be a set of small sets that are distinct and could be used for the instructions (see below). If the instruction set is small (like in Brainfuck) we would not need the complex Zermelo–Fraenkel sets. 

### stack

Will there be a stack? Probably not. There's already a heap and you can simply put your data anywhere in the heap. 

## instruction set

### basics 

_The instruction set is not defined at this point._

Each instruction has a fixed number of parameters. There could be instructions with many parameters and some might have none. But we don't need a third set notation for instructions. So Zermelo–Fraenkel (ZF) is used. 

Some instructions that would be useful:

* write value `X` to address `Y`
* store union/difference/intersection of `X` and `Y` to `Z`
* increment/decrement value at address `X`
* jump backwards/forward by `X`
* jump backwards/forward by `X` if value at address `Y` is not `∅`
* read character (Unicode code unit) to `X`
* print character (Unicode code unit) at `X`

et cetera.

However, it might be more fun to use simpler commands. The eight commands used by brainfuck would be enough to make it Turing complete.  And the whole idea is to use set operations for everything. 

### input and output

There must at least be a way to read input from the command line and parse it as a ZF natural number. Characters can be converted. Just as we usually store a number for each character. But we could also allow users to use set notation. 
If the user writes "{{}}" it should be written to memory as that set. But that is a nested set and would break the machine.

Output must also be possible using this notation. Possibly even using [] {} and other pairs or parenthesis to highlight matching pairs. And "∅" instead of "{}".

There can be instructions for the same using Hindu–Arabic numerals (0-9) but this could be seen as heresy to The Great Set.

Possibly there will be operations for strings. So the VM would read/write the values as Unicode characters. Strings could be delimited by `∅`, similar to strings in C.




