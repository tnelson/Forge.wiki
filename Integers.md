Forge provides you some integers by default to work with in your spec as well as operators on those integers. There are two types of integers in Forge: integer **values** (e.g. 4) and integer **atoms** (e.g. the atom representing 4).

## Operators
In the following, "atoms" is a set of integer atoms and "value" is an integer value. The following operators operate on integer values:
 - `add[<value-a>, <value-b> ...]`: returns the value of the sum value-a + value-b + ...
 - `subtract[<value-a>, <value-a> ...]`: returns the value of the difference value-a - value-b - ...
 - `multiply[<value-a>, <value-b> ...]`: returns the value of the product value-a * value-b * ...
 - `divide[<value-a>, <value-b> ...]`: returns the value of the left-associative integer quotient (value-a / value-b) / ...
 - `remainder[<value-a>, <value-b>]`: returns the remainder for doing integer division. Note that if value-a is negative, the result will also be negative. Note that integer wrap-around may affect the answer.
 - `abs[<value>]`: returns the absolute value of value
 - `sign[<value>]`: returns 1 if value is > 0, 0 if value is 0, and -1 if value is < 0
 - `sum x : <e> | <ie>`: [sums](#sum-quantification) over ie for all atoms in e. This is useful when you want to sum over a field of a sig, but duplicates exist. For instance, consider `sig A { i: one Int }` and `sum a: A | a.i`. The latter will include duplicates, while `sum[A.i]` would not.


## Comparison operators on values
You can compare integer values using the operators `<`, `<=`, `>`, and `>=`.


## Converting between Int atoms and int values
To convert between sets of integer atoms and integer values there are the following operations:
 - `sing[<value>]`: returns a set containing the int atom that represents the given value
 - `sum[<atoms>]`: returns the sum of the values that are represented by each of the int atoms in the set
 - `max[<atoms>]`: returns the maximum of all the values represented by the int atoms in the set
 - `min[<atoms>]`: returns the minimum of all the values represented by the int atoms in the set


## Sum quantification
You should be cautious using `sum[<atoms>]` when you union what you're taking the sum of, since unions do not preserve duplicates. Instead, Forge provides a different way to sum using a syntax similar to quantification:
```
sum <x>: <relation> | { <int-expr> }
```
Above, "x" is a variable name, "relation" is the relation you are quantifying over (currently only arity-1 relations are supported), and "int-expr" is an expression that evaluates to an **integer value**. The result of this entire expression is also an **integer value**.

This counts duplicate integer values provided the atoms (of any type) in "relation" are different. The following example illustrates the difference between `sum` as a function vs. as a quantifier
```
inst duplicates {
    A = A0 + A1
    time = A0 -> 1 + A1 -> 1
}
------------
sum[A.time]  -- evaluates to the value 1
sum a: A | sum[a.time]  -- evaluates to the value 2
```

Note that it's often necessary to wrap the inside expression in `sum[...]`, `max[...]`, or `min[...]`, since this expects an integer value expression not an atom expression.


## Other things special to Ints
Forge also exposes the `succ` relation (`Int -> Int`) where each int atom points to its successor (e.g. the int atom 4 points to 5). The maximum int atom does not point to anything.

Note that overflows in Forge are treated as wrapping around. In other words, `add[7, 1]` evaluates to `-8` and similarly for other operations.

[[Bounds|Bounds]] on Integers are specified using a bitwidth (so specifying 7 Int gives you -64 to 63) instead of the number of ints.
