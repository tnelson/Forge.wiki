Forge supports testing in two different ways: `example`s and `test expect`
blocks. Both will be solved without opening the visualizer, which makes them
well-suited for building test suites for your predicates.

## Examples

The `example` syntax lets you write individual test cases within your Forge spec. 
Here's an example... `example` statement, from a spec of the game Tic-TacToe:

```alloy
example diagonalPasses is {some brd: Board | winningDiag[brd, X] } for {
  Board = Board0
  X = X0 O = O0
  A = A0 B = B0 C = C0
  inverse = A->C + B->B + C->A
  places = Board -> (A -> A + B -> B + C -> C ) -> X
}
```
The block within the second pair of braces must always be a concrete instance. That is, a series of assignments
for each relation to some set of tuples, defined over atom names. Relation names may be used in place of atoms only
if the block has previously defined the relation, allowing straightforward substitution.

## Test-Expect Blocks

If you want to do multiple runs/checks for testing purposes, use a `test expect` block.  
Here's an example `test expect` block with a variety of assertions: 

```alloy
test expect {
    {foo} is sat    -- we expect foo to be sat and raise an error otherwise
    {bar} is unsat  -- we expect bar to be unsat and raise an error otherwise
    mytest : {foo} is sat        -- tests can (and should!) be named
    {foo} for 3 Node is sat      -- bounds can be given 
    {foo} for inst is sat        -- concrete instances can be given     
}
```

## Interaction with Check-ex-spec

Both of these two forms will be recognized by Check-ex-spec as providing a concrete test. However,
not all assignments are supported by Check-ex-spec; see assignment writeups for more details.
