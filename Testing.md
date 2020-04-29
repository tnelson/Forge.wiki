If you want to do multiple runs/checks for testing purposes, use a `test expect` block. They can contain several assertions which get solved without opening the visualizer. Here's an example `test expect` block with a variety of assertions: 

```alloy
test expect {
    {foo} is sat    -- we expect foo to be sat and raise an error otherwise
    {bar} is unsat  -- we expect bar to be unsat and raise an error otherwise
    mytest : {foo} is sat        -- tests can be named
    {foo} for 3 Node is sat      -- bounds can be given 
    {foo} for {#Node=3} is sat   -- instances can be given 
    <|T|> {done[T.term]} is sat  -- traces can be tested   
}
```