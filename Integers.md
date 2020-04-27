Forge provides you some integers by default to work with in your spec as well as operators on those integers. There are two types of integers in Forge: integer **values** (e.g. 4) and integer **atoms** (e.g. the atom representing 4).

In the following, "atoms" is a set of integer atoms and "value" is an integer value. The following operators operate on integer values:
 - `add[<value-a>, <value-b> ...]`: returns the value of the sum value-a + value-b + ...
 - `subtract[<value-a>, <value-a> ...]`: returns the value of the difference value-a - value-b - ...
 - `multiply[<value-a>, <value-b> ...]`: returns the value of the product value-a * value-b * ...
 - `divide[<value-a>, <value-b> ...]`: returns the value of the left-associative integer quotient (value-a / value-b) / ...
 - `remainder[<value-a>, <value-b>]`: returns the remainder for doing integer division. Note that if value-a is negative, the result will also be negative. Note that integer wrap-around may affect the answer.
 - `abs[<value>]`: returns the absolute value of value
 - `sign[<value>]`: returns 1 if value is > 0, 0 if value is 0, and -1 if value is < 0
 - `sum x : <e> | <ie>`: sums over ie for all atoms in e. This is useful when you want to sum over a field of a sig, but duplicates exist. For instance, consider `sig A { i: one Int }` and `sum a: A | a.i`. The latter will include duplicates, while `sum[A.i]` would not.
 
To convert between sets of integer atoms and integer values there are the following operations:
 - `sing[<value>]`: returns a set containing the int atom that represents the given value
 - `sum[<atoms>]`: returns the sum of the values that are represented by each of the int atoms in the set
 - `max[<atoms>]`: returns the maximum of all the values represented by the int atoms in the set
 - `min[<atoms>]`: returns the minimum of all the values represented by the int atoms in the set

Forge also exposes the `succ` relation (`Int -> Int`) where each int atom points to its successor (e.g. the int atom 4 points to 5). The maximum int atom does not point to anything.

Note that overflows in Forge are treated as wrapping around. In other words, `add[7, 1]` evaluates to `-8` and similarly for other operations.

[Bounds](#bounds) on Integers are specified using a bitwidth (so specifying 7 Int gives you -64 to 63) instead of the number of ints.
