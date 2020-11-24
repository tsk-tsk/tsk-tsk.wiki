Running of a Scala program directly by a shell is possible provided that the Scala file is made executable
(`chown +x YourProgram.scala`) and that it is at the same time valid shell and valid Scala program.

That can be achieved by starting the file with `// 2> /dev/null \` line, then having a `/*` line, then some shell
code in the following lines and then a `*/` line, after which the actual Scala source code follows - example:

```scala
// 2> /dev/null \
/*
source $(curl -sL git.io/boot-tsk | sh)
run
 */
object Hello extends App { println("Hello") }
```

This way the script stays valid Scala (first line: an inline comment, next lines: a block comment, rest: regular Scala)
and at the same time it can be usefully run by the shell - here is how shell interprets it:
1. This first line is an invalid attempt of execution of a program (because `//` is not a file - it is the top-level
   root directory). The shell normally displays a respective error, but the `2> /dev/null` part suppresses it.
   The last character of the line (`\`) indicates that the line hasn't yet ended and it continues at the next line.
2. The second line (`/*`) is treated as `//` "program"'s arguments and is being expanded according to the shell rules
   into something like `/bin /boot ... /usr /var` but since the "program" can't be run it does not matter.
3. The third line (starting with `source`) brings into the scope of the current shell session multiple variable
   and function definitions (the actual TSK code), including the default values for settings like Scala, Coursier
   and Bloop versions. Nothing big like JVM, Coursier, Bloop or libraries gets installed yet at this point, the only
   side effect is that the TSK is downloaded to the `.tsk` directory under the user's home.
4. The lines preceding the `run` helper function call define all settings required by the Scala program (like list of
   libraries that the program uses). The list of all available settings is documented in the next section.
5. The `run` helper function prepares the program for the execution (which includes making sure all the tools
   and libraries are downloaded) and finally executes the program with a Java Virtual Machine. When the Scala program
   ends running, the script exits, because `run` is using `exec` internally (script process gets replaced by JVM
   process), so the shell won't see (and won't be confused) the Scala source code, nor by the closing of the Scala comment
   block (`*/`).

TSK relies on the fact, that by default shells don't stop at the first error (the attempt of execution of invalid `//`
program). This, combined with another shell feature (`\` at the end of the line) allows one to create a working shell
script, which is at the same time fine Scala for the standard, unmodified Scala compiler.
