When you [run](#running-your-spec) your spec, depending on the type of run you use, Forge will either look for instances that satisfy the predicates you wrote, or look for counterexamples to the assertion you wrote. When it finds them (or doesn't) it launches a window in your browser that displays the instances. See the [run](#run) and [check](#check) sections for the different displays Sterling has in various scenarios.

The basic representation of the visualization is a graph showing all the atoms in that instance and the relations between them. You can also view an alternate depiction of the instance in the table view tab. To keep visualizations neat, Sterling will not show you any [Int](#integers) atoms that are not in any relation in that instance.

### Evaluator

The evaluator provides a repl that lets you query instances with a language very similar to Forge itself. There are some minor differences between the evaluator language and Forge itself:

- Individual atoms can be directly referenced by name
- Exact values of expressions are returned
- Higher order quantification is allowed

Other minor differences may exist as language features are added.

The evaluator can also be given commands like `--version` (`-v`) to show the version of Forge being used or `--help` (`-h`) to show the file being run.

### Custom Visualizations: Script View

You can find documentation on the Alloy visualization library, which you use to write scripts in Sterling, [here](https://alloy-js.github.io/alloy-ts/). A basic example, to help you get started, can be found [here](http://cs.brown.edu/courses/csci1710/pages/notes/js/feb8.js). A more advanced example, involving "visualizing" music, is [here](https://github.com/miasantomauro/mia-isp-spring-2021/tree/main/musical%20scales).