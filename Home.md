# Introduction

TSK - The Scripting Kit aims to deliver the best possible experience of writing scripts in Scala.
It tries to marry the quick turnaround and zero-dependency approach of the Unix shell with the compile-time safety,
modern functional programming features and rich library ecosystem of Scala.

This page will explain you the basics of TSK, so you become comfortable with editing the scripts;
it will then demo the most important features of TSK, notably libraries and repositories, so your scripts can take the full advantage of
rich Scala ecosystem.

# TSK Basics
## The anatomy of a TSK-powered script

Let's recall the URLGrep script presented in the README:
```scala
// 2> /dev/null; source $(curl -sL https://git.io/boot-tsk | sh); run; exit

object URLGrep {

  def main(args: Array[String]) = {
    val urls = for {
      line  <- io.Source.stdin.getLines()
      token <- line.split("\\s+")
      clean <- token.split("[\"']")
      if util.Try(new java.net.URL(clean)).isSuccess
    } yield clean
    urls.toSet.toSeq.sorted.foreach(println)
  }

}
```

It starts with a line, that Scala compiler recognizes as a line comment (`// any sequence of characters up to end of line` syntax), something to ignore while doing its work.

However, first and foremost, the script is executed by a Unix shell. For the shell that line is not a comment (shell comments start with `#`), it is a sequence of instructions to execute. Look how would the shell syntax highlighting work for that line:
```shell
// 2> /dev/null; source $(curl -sL https://git.io/boot-tsk | sh); run; exit
```
Suddenly the grey comment is full of colours! What are the instructions about then? Let's see. Note, that in shell the semicolon character (`;`) is used to separate statements which occur in a single line. It's an equivalent of writing the same statements in multiple lines like that:
```shell
// 2> /dev/null
source $(curl -sL https://git.io/boot-tsk | sh)
run
exit
```
So we've got four distinct instructions that the shell is going to execute - let's discuss them one by one.

### Scala compiler pacifier

```shell
// 2> /dev/null
```
Hides shell commands from the Scala compiler.

Without it, the Scala compiler would trip on the shell instructions that follow, preventing compilation, generating red squiggles
in editors and other problems in Scala tooling.

For the shell it's an invalid instruction - technically it is an attempt to execute a program specified by a path (`//`)
but the path doesn't lead to any executable file but to a directory - to the root directory (`/`, as slashes at the end of a path
are ignored). Shell detects the problem and reports it dutifully, but we suppress the error messages (`bash: //: Is a directory`) by redirecting them to `/dev/null`.

How is the error not stopping the shell from executing past that point? Well, by default shells don't stop on an error :smiley: -
TSK leverages that quirk to harmoniously combine two different syntaxes in one file.

### TSK functions import

```shell
source $(curl -sL https://git.io/boot-tsk | sh)
```
Ensures that TSK is installed and makes its definitions available in the current scope.

The shell construct `command_one $(command_two)` runs the `command_two` and passes its output as an argument to the `command_one` invocation.
So in this case the `curl -sL https://git.io/boot-tsk | sh` command is being run first: `curl` downloads `boot-tsk`,
the TSK bootloader script and pipes it (` | sh`) to the shell for evaluation.
The bootloader installs the actual TSK and outputs the path to the actual TSK file.
The path to TSK is then passed to the `source` command, which evaluates it, so all TSK definitions (most notably the `run` function)
end up in the current scope and can be called later.

### TSK execution

```shell
run
```
Ensures that all required dependencies are downloaded, sources are compiled, runs the Scala program and exits the script.

This is where the most of TSK action takes place. Various aspects of the runtime behaviour are controlled by TSK environment
variables that you can set earlier in the TSK preamble. The most important of these variables is `dependencies` which
enumerates libraries, that the script will use. The full reference of variables is available [here](https://github.com/tsk-tsk/tsk-tsk/wiki/Variable-reference).

### Ensuring a clean fallback exit

```shell
exit
```

Makes sure that the shell never tries to execute Scala code.

There can be situations in which TSK is neither available locally nor can be downloaded, for example because of a temporary network failure.
In these scenarios the `source` step would fail, `run` function would have no chance to exit the script because it would be not defined.
The explicit `exit` at the end of the TSK preamble is a last resort protection from shell trying to execute the Scala code mindlessly
(and with potential harm, remember that by default shells simply carry on and don't exit on failure).

## Runtime overview

## Resource aftermath

# Features

## External libraries
