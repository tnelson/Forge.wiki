## Running your Spec
There are two primary ways of running your spec. You can either as Forge to show you instances that satisfy a predicate you wrote with the [run](#run) command, or ask Forge to look for counterexamples to a predicate you wrote with the [check](#check) command.

### Run
The run command can be used in a few different ways, show below:
```
<run-name>: run <pred> for <bounds>
<run-name>: run { <expr> } for <bounds>
```
Note that the run-name is optional to provide, but is helpful to distinguish what different run commands are showing.

When using the run command, Forge will display possible worlds (instances) where the predicates or expressions you specified evaluate to true, within the given bounds. Instances are displayed in [Sterling](#sterling-visualizer). If no such instances are found, "UNSAT" is displayed.

When no more satisfying instances can be found, Sterling displays "No more instances found".

### Check
The check command is used to ask Forge to look for counterexamples to a given set of predicates, i.e. instances where the predicate or expression evaluates to false. The syntax is the same as for the run command, just with the keyword `check` instead:
```
<check-name>: check <pred> for <bounds>
<check-name>: check { <expr> } for <bounds>
```
If no counterexamples are found, Sterling displays "No counterexamples found. Assertion may be valid". When no more counterexamples can be found, Sterling displays "No more instances found".

## Bounds
Forge is a _bounded_ model finder, meaning it can only look for instances up to a certain bound. You can specify bounds in two seperate ways in Forge: using [numeric bounds](#numeric-bounds) or [instance bounds](#instance-bounds).

### Numeric bounds
The most basic way of specifying bounds in Forge is using the max set size for each sig. If no bound is specified, Forge defaults to allowing up to 4 of each atom (except for [Ints](#integers), where the bound specifies the bitwidth). To add a bound to a run/check statement in a model with an Atom and Node set, you can do:
```
run <pred> for 5 Atom
run <pred> for 5 Atom, 4 Node
```
Note that this sets an upper bound on the instances Forge will show you. In other words, Forge will show you instances satisfying the predicate with **up to** the bound you specify (except Ints, where bounds are always exact). If you instead want to set an **exact** bound, you can do:
```
run <pred> for exactly 5 Atom
run <pred> for exactly 5 Atom, exactly 4 Node
```
You can also mix-and-match exact and upper bounds as follows:
```
run <pred> for 5 Atom, exactly 4 Node  -- up to 5 Atom, but exactly 4 Node
```

### Instance bounds
Instance bounds allow you to encode specific instances that you want Forge to run on. When creating an instance bound, you specify what each set and relation should look like, which then allows you to [test](#testing-your-spec) your predicates on that specific instance. The syntax for defining an instance bound is show below for a model with an Atom set and relation from Atoms to Atoms.
```
inst myAtomWorld {
    Atom = Atom0 + Atom1 + Atom2
    rel = Atom0->Atom1 + Atom1->Atom2 + Atom2->Atom1
}
```
To run or check using this as a bound, you can simply do:
```
run <pred> for myAtomWorld
check <pred> for myAtomWorld
```
See the [run](#running-your-spec) section for more information on how to write run and check statements.

See the [[Instance Documentation|Instances]] for more information about writing instances.

## Testing your Spec


## Sterling Visualizer
When you [run](#running-your-spec) your spec, depending on the type of run you use, Forge will either look for instances that satisfy the predicates you wrote, or look for counterexamples to the assertion you wrote. When it finds them (or doesn't) it launches a window in your browser that displays the instances. See the [run](#run) and [check](#check) sections for the different displays Sterling has in various scenarios.

The basic representation of the visualization is a graph showing all the atoms in that instance and the relations between them. You can also view an alternate depiction of the instance in the table view tab. To keep visualizations neat, Sterling will not show you any [Int](#integers) atoms that are not in any relation in that instance.

### Evaluator

The evaluator provides a repl that lets you query instances with a language very similar to Forge itself. There are some minor differences between the evaluator language and Forge itself:

- Individual atoms can be directly referenced by name
- Exact values of expressions are returned
- Higher order quantification is allowed

Other minor differences may exist as language features are added.

The evaluator can also be given commands like `--version` (`-v`) to show the version of Forge being used or `--help` (`-h`) to show the file being run.

### Projection
