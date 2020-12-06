### Introduction

You can run Scala programs directly in a shell whenever:
1. the Scala file has the executable bit set (run `chown +x YourProgram.scala`)<sup>[1](#TSK_extra_requirement)</sup>
2. it is a valid shell program at the same time
3. the shell program does whatever is necessary to turn the Scala source into executable form and to run it

This page goes into details of the 2nd point and gives an overview of the 3rd one.

TSK relies on the fact, that by default shells don't stop at the first error. This, combined with another shell feature
(`\` at the end of the line) allows one to create a working shell script, which is at the same time fine Scala for the standard,
unmodified Scala compiler.

Consider the following example, syntax-highlighted as Scala source in the left column and as shell source in the right column:

<table>
<tr>
  <th>Scala</th>
  <th>Shell</th>
<tr>
  <td>

```scala
// 2> /dev/null \
/*
source $(curl -sL git.io/boot-tsk | sh)
run; exit
 */
object Hello extends App { println("Hello") }
```

  </td>
  <td>

```shell
// 2> /dev/null \
/*
source $(curl -sL git.io/boot-tsk | sh)
run; exit
 */
object Hello extends App { println("Hello") }
```

  </td>
</tr>
</table>

### Scala compiler perspective

If you wear Scala compiler glasses (the left column), you will recognize an inline comment (line 1), then a block
comment spanning lines 2 to 5 and then a Scala program (singleton `object` extending the `App` trait).
It's only when you read it as a programmer, then the content of the comments is bit unusual, but the compiler ignores
it anyway. 

### Shell interpreter perspective

Things get more interesting if you try to wear Shell interpreter glasses (the right column):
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
   process), so the shell won't see (and won't be confused by) the Scala source code, nor by the closing of the Scala comment
   block (`*/`). The `exit` at the end is an additional safety measure to prevent shell from trying to interpret Scala.
   It is for situations when `source` fails and therefore `run` is not defined (for example if network is unavailable
   and TSK is not stored on the machine yet)

### Consequences

While Scala compiler checks your program before running, shell does not, so care needs to be taken to ensure that the shell preamble is correct. When you use IDE or a smart editor, they like to automatically insert some code to the top of the file (like automatic package declaration or import organization). If the import or package keyword gets put before the TSK preamble, then shell will try to run them. Usually nothing bad will happen apart from some errors being displayed to standard error. But if import or package programs exist on the system, then they will be run.

Running a TSK-powered script may take some time on a fresh system, because a number of dependencies, including some big ones need to be downloaded during first run. Be especially mindful that when you prepare a Docker image which needs to be starting up quickly, do not only ADD your script on it, but also RUN your script in some no-operation mode (for example with --help or --version, depends on your script). This way the dependencies will be installed to the image already during the build and your container will start up fast.

-----
<a name="TSK_extra_requirement">1</a> An additional requirement of TSK is that the script file name ends with `.scala`. The limitation comes from current implementation (internal usage of Bloop) but it comes with certain benefits: good editor support and easy upgrade path to a proper Scala project when the script grows.