- _MancJS_, [Wednesday 3rd August 2016](http://mancjs.com/#redux-and-typing)

- Jack Wearden on [Miller](https://github.com/NotBobTheBuilder/miller)
  - [jackwearden.co.uk](https://www.jackwearden.co.uk/(

> Miller is a static analysis tool for JavaScript.

> It infers the types of expressions and looks for contradictions where it can.

> Take a look at the test scripts for some examples of what kinds of type errors can be checked at compile time.

> ### Usage

>  `sbt assembly` will generate a JAR that you can run.

> `./miller.jar` filename.js will run miller on a file, alternatively just `miller.jar` will open a REPL (close with ctrl-D)

- Miller named after Arthur (playwright) not George
- Jean Claude Van $Lambda$

...

- as programmers we're most effective when thinking about domain meanings
  - thinking about errors etc not helpful, hence FP
- "FP composes smaller components", takes well-defined behaviour, lets other libraries etc. handle implementation
  - compose big sections
- in JS "we know what types are intuitively", not statically checked
  - certain behaviours defined in different types and in terms of other types