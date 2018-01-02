I will prove that Premier is Turing Complete, by showing any Tag System can be represented as a Premier program.

## Tag System

A tag system can be represented as a 3-tuple (**m**, **Σ**, **P**), where:

 - **m** is a positive integer,
 - **Σ** is a finite alphabet of symbols,
 - and **P**, a set of productions.

**Σ** should also have a halting symbol. (Note that some examples use the length of the word to be a halting condition.) Computing a tag system also involves an initial word, on which computations are performed. This computation goes like this:

 1. Let **c** be the first symbol of the initial word **w**.
 2. Append the appropriate production from **P** by **P**[**c**] to **w**.
 3. Remove the first **m** characters from **w**.
 4. Repeat until **c** is a halting symbol.

For example, let's consider the tag system (3, {a, b, H}, {a -> bbbbb, b -> aH}), where H is the halting symbol. With an initial word `aaaaa`, the computation would look like this:

```
aaaaa
   aabbbbb
      bbbbbbbbb
         bbbbbbaH
            bbbaHaH
               aHaHaH
                  HaHbbbbb
```

Note that the leading indentation grows by `m` each step.

## Reduction

Now, a correspondence between Premier and any tag system can be made. Let's translate a tag system (**m**, **Σ**, **P**) into Premier. To obtain the specific behavior demonstrated above (that is, outputting sufficient indentation), each program must start like this:

```
o' i*nQiLnIUp
```

Additionally, the last line must be the initial word (stored in Premier's data section). Next, to encode the halting symbol **H**, one adds ``:`H= "0e"\*T`` to the program, replacing `H` with **H**. (Any termination logic may be substituted instead. For example, to have the ending condition be words of length `1`, one could use `Qli-1 = "0e"\*T`.)


Now, for each (**S**, **T**) &in; **P**, where **S** is the symbol and **T** is the resultant production, append:

```
:`S= "T"\*A
```

to the program, replacing `S` and `T` with **S** and **T** respectively.

To encode **m**, add the symbol `>` to the program (**m** - 1) times. Finally, add `IC` to the program.

## Example

Using Wikipedia's Collatz Conjecture 2-tag system (2, {a,b,c}, {a -> bc, b-> a, c -> aaa}), or:

```
2-tag system 
    Alphabet: {a,b,c} 
    Production rules:
         a  -->  bc
         b  -->  a
         c  -->  aaa
```

The resultant program would be, for initial word `aaa`:

```
o' i*nQiLnIUpQli-1="0e"\*T:`a="bc"\*A:`b="a"\*A:`c="aaa"\*A>IC
aaa
```