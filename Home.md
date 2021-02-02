# Introduction

TSK - The Scripting Kit aims to deliver the best possible experience of writing scripts in Scala.
It tries to combine the quick turnaround and zero-dependency approach of the Unix shell with the compile-time safety,
modern functional programming features and rich library ecosystem of Scala.

This page will explain you the basics of TSK, so you become comfortable with editing the scripts;
it will then demo the most important features of TSK, notably libraries and repositories, so your scripts can take the full advantage of
rich Scala ecosystem.

---

# TSK Basics

If you are like me, you will want to get some comprehension of how things are going to work before running them.
This section aims to give you the basic understanding of how TSK works:
- <a href="#anatomy-of-a-tsk-powered-script">what goes into a script</a>
- <a href="#runtime-overview">what happens at the run time</a>
- and <a href="#resource-aftermath">what resources are used</a>

Later sections refer to the information presented here.

If you are more into live experiments, that's fine! Feel free to skip straight to the <a href="#features">TSK features</a> or simply check out the [examples](https://github.com/tsk-tsk/tsk-tsk/tree/trunk/examples), that you can run, tweak and check the results.

## Anatomy of a TSK-powered script

Let's recall the URLGrep script presented in the [README](https://github.com/tsk-tsk/tsk-tsk/blob/trunk/README.md#example):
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

Leaving stylistic choices aside, it is a syntactically valid Scala source file. One detail that stands out in particular is the first line.
Formally it is a Scala line comment (`// any sequence of characters up to end of line` syntax) - so Scala compiler ignores it anyway -
but usually comments are meant to contain some helper information for humans. In TSK-powered scripts however, the first line(s) are meant to be executed by a Unix shell. These lines are called TSK preamble.

So the high-level anatomy of a script powered by TSK is:
- TSK preamble (shell commands disguised as Scala comment)
- Scala source code

Let's discuss both!

### TSK preamble

Unlike Scala, a Unix shell does not treat lines starting with `//` as comments (shell comments start with `#`).
For a Unix shell the TSK preamble is simply a sequence of instructions to execute.
Look how would the shell syntax highlighting work for that line:
```shell
// 2> /dev/null; source $(curl -sL https://git.io/boot-tsk | sh); run; exit
```
Suddenly the grey comment is full of colours! What are the instructions about then? Let's discuss them one by one.

#### Scala compiler pacifier

```shell
// 2> /dev/null
```
*or*, a more powerful form:
```shell
// 2> /dev/null \
/*
# put other shell instructions here
# in multiple lines
*/
```

<details><summary>Hides shell commands from the Scala compiler. (<i>click to expand</i>)</summary>
Without it, the Scala compiler would trip on the shell instructions that follow, preventing compilation, generating red squiggles
in editors and other problems in Scala tooling.

For the shell it's an invalid instruction - technically it is an attempt to execute a program specified by a path (`//`)
but the path doesn't lead to any executable file but to a directory - to the root directory (`/`, as slashes at the end of a path
are ignored). Shell detects the problem and reports it dutifully, but we suppress the error messages (`bash: //: Is a directory`) by redirecting them to `/dev/null`.

How is the error not stopping the shell from executing past that point? Well, by default shells don't stop on an error :smiley: -
TSK leverages that quirk to harmoniously combine two different syntaxes in one file.

The more powerful form of the pacifier leverages the [shell line-continuation character (`\` at the end of the line)](https://www.gnu.org/software/bash/manual/html_node/Escape-Character.html#Escape-Character) and the fact, that `/*` marks the beginning of a Scala block comment.
Thanks to it you no longer need to cram all shell instructions in a single line, which comes handy if you want to use external libraries.
Here is how the URLGrep's preamble would look with the powerful compiler pacifier:
```shell
// 2> /dev/null \
/*
source $(curl -sL https://git.io/boot-tsk | sh)
run
exit
*/
```
Note, that the shell won't execute the last line (closing of Scala block comment - `*/`) because it is placed after the `exit`.

</details>

#### TSK functions import

```shell
source $(curl -sL https://git.io/boot-tsk | sh)
```

<details><summary>Ensures that TSK is installed and makes its definitions available in the current scope. (<i>click to expand</i>)</summary>

The shell construct `command_one $(command_two)` runs the `command_two` and passes its output as an argument to the `command_one` invocation.
So in this case the `curl -sL https://git.io/boot-tsk | sh` command is being run first: `curl` downloads `boot-tsk`
(the TSK bootloader script) and pipes it to the shell for evaluation.
The bootloader installs the actual TSK and outputs the path to it.
The path to TSK is then passed to the `source` command, which evaluates it, so all TSK definitions (most notably the `run` function)
end up in the current scope and can be called later.
</details>

#### TSK execution

```shell
run
```

<details><summary>Ensures that all required dependencies are downloaded, sources are compiled, runs the Scala program and exits the script.(<i>click to expand</i>)</summary>
This is where the most of TSK action takes place. Various aspects of the runtime behaviour are controlled by TSK environment
variables that you can set earlier in the TSK preamble. The most important of these variables is `dependencies` which
enumerates libraries, that the script will use. The full reference of variables is available <a href="https://github.com/tsk-tsk/tsk-tsk/wiki/Variable-reference">here</a>).
</details>

#### Last-resort exit

```shell
exit
```

<details><summary>Makes sure that the shell never tries to execute Scala code. (<i>click to expand</i>)</summary>

There will be situations in which TSK is neither available locally nor can be downloaded, for example because of a temporary network failure.
In these scenarios the `source` step will fail, `run` function will have no chance to exit the script because it won't even be defined.
The explicit `exit` at the end of the TSK preamble is the last-resort protection from shell trying to execute the Scala code mindlessly -
and with potential harm! :fearful: Remember that (by default) shells simply carry on and don't exit on failure.
</details>

### Scala source code

This is just valid Scala syntax, plain and simple. If it's boring then that is by design, sorry! :smile: No special constructs,
nothing that wouldn't be supported (or understood) by the existing Scala tooling. You can use all Scala constructs you would normally use
in your Scala programs, but mind, that Scala compiler plugins (like the [Kind Projector](https://github.com/typelevel/kind-projector)) are not supported currently and possibly neither in the future. The TSK philosophy is to help you kick-start a thing, and to help you migrate
to a fully blown (SBT / Mill) project when you need it, but not to try to replace the build tools.

## Runtime overview

Because a script which is powered by TSK can be run even on some pretty minimal systems (as long they contain shell and `curl` / `wget`),
quite a lot may be happening during a script run (during the first run in particular).

Below is what is going to happen if you run the [example from README](https://github.com/tsk-tsk/tsk-tsk/blob/trunk/README.md#example)
on a fresh Fedora Docker image. The steps can be marked with:
- a single asterisk (*), meaning it is cached by default - it will be skipped during the subsequent runs
(thanks to results of that step being cached on the disk).
- a double asterisk (**), meaning that the step is not cached by default but can be made cached by a simple preamble tweak (described later)

Without further ado, here's what happens when you run `./URLGrep.scala`:
- the shell sees the Scala compiler pacifier (e.g. `//`), reports an error (which gets suppressed) and carries on
- curl downloads the TSK bootloader script (**)
- the TSK bootloader script downloads the actual TSK (**)
- the shell sources the TSK definitions. This is side-effect free, but some small programs (like `uname`) are being run to detect
the system and what is available already there. Additionally the script invocation arguments are being captured for your convenience,
so you don't need to pass them explicitly to `run` function invocation.
- `run` invocation fetches the remaining dependencies, compiles and executes the Scala program using a Java Virtual Machine:
  - [Coursier](https://get-coursier.io/) gets installed (*)
  - [Bloop](https://scalacenter.github.io/bloop/) gets installed using Coursier (*)
  - Bloop configuration is generated to the `.bloop` directory under the script's base directory (*)
    - all dependencies of the script get downloaded using Coursier (*)
  - Java Virtual Machine gets installed using Coursier (*)
  - Scala code gets compiled using Bloop (results of the compilation land to one of the `.bloop` subdirectories). This is not cached in the current version of TSK, but the compilation is incremental anyway, so recompiles are quite fast. This is likely to be even faster in the future [with the caching added](https://github.com/tsk-tsk/tsk-tsk/issues/21).
  - Java Virtual Machine is launched to execute the compiled Scala program
- `exit` is *not* being called because the script process has been already replaced by the JVM (it's done using `exec` call). But in case of TSK download failure the `run` function would be not defined and `exit` would stop the shell

## Resource aftermath

While TSK feels almost like Bash, it is powered by quite a few dependencies, which must leave their footprint on the executing machine.

### Directories

TSK stores data in the following locations:
- `$HOME/.tsk` - cached versions of TSK (bootstrap and main scripts), Coursier and Bloop
- `$COURSIER_CACHE` (or Coursier's [default](https://get-coursier.io/docs/cache) - `$HOME/.cache/coursier` on Linux) - JVM and libraries
- `<script's base directory>/.bloop` - dynamically generated metadata needed by Bloop in order to compile the script and by IDEs/editors in order to support intelligent code edit and navigation features

TSK doesn't offer any automated uninstallation, but deleting the above directories will wipe it out completely. This is also a safe operation
because these directories are only caches for files that are either downloaded or derived from sources, so the worst consequence of deleting
them will be that some time is spent for their regeneration.

In case you happen to run TSK-powered scripts in a repository that is using Bloop already, be advised that TSK creates a Bloop project named
after the script file name, without `*.scala` extension (for the example from the README it is `URLGrep`). A conflict will occur if you
name your Bloop project the same and you might need to delete the `.bloop` directory and rename either the script or the project.
Future versions of TSK will detect and properly report this situation.

### Disk space and bandwidth

The first run of a TSK-powered script (when cache can't be used yet) downloads and caches about 0.5 GB of dependencies on a fresh Fedora. The biggest individual files are JDK (in zipped and also unpacked form), Coursier, Scala (compiler and library) and Bloop:
```
[root@969072f595a8 ~]# find . -printf '%s %p\n'| sort -nr | head -10
104073116 ./.cache/coursier/v1/https/github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u275-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u275b01.tar.gz
65420442 ./.cache/coursier/jvm/adopt@1.8.0-275/jre/lib/rt.jar
58021744 ./.tsk/cs-v2.0.0
52740040 ./.cache/coursier/jvm/adopt@1.8.0-275/src.zip
30579829 ./.cache/coursier/v1/https/repo1.maven.org/maven2/org/scala-lang/scala-library/2.12.12/scala-library-2.12.12-javadoc.jar
18334657 ./.cache/coursier/jvm/adopt@1.8.0-275/lib/tools.jar
17842448 ./.cache/coursier/jvm/adopt@1.8.0-275/lib/ct.sym
17512616 ./.cache/coursier/jvm/adopt@1.8.0-275/jre/lib/amd64/server/libjvm.so
16477880 ./.cache/coursier/v1/https/repo1.maven.org/maven2/org/scala-lang/scala-compiler/2.12.12/scala-compiler-2.12.12-javadoc.jar
13519037 ./.tsk/bloop-2.12_1.4.4-2-f9fd96b8
```
Some (typically much smaller) additional space will be consumed by extra libraries used by script and by results of script compilation.

### Process space

At the moment, every invocation of a TSK-powered script starts Bloop (unless it's running already), which keeps running in background
in order to speed up subsequent compilations of the script (in case it's modified and re-run).

# Features

## External libraries

Very often the standard libraries of Scala and Java are not good (or fun!) enough to solve a scripting task in a satisfying manner.
Fortunately TSK makes it a breeze to use any library, as long as it is published to a maven repository.

### Basics

TSK will download and use all libraries that you specify in the `dependencies` environment variable, which you set in the script's preamble,
at any place before `run`. The variable is expected to contain a list of whitespace-separated library coordinates in the format used by Coursier (`groupId::artifactId:version` for Scala libraries or `groupId:artifactId:version` for Java libraries - if you're familiar with SBT
then you'll recognize that the colon `:` matches the function of SBT's percent `%` character). Each specified library is fetched with its all
transitive dependencies.

Because most often the length of `dependencies` variable is relatively large, it makes sense for the script's preamble to use
the longer form of the <a href="#scala-compiler-pacifier">Scala compiler pacifier</a> - here's how a preamble could look like if you wanted
your script to use ZIO (Scala-based) and jsoup (Java-based) libraries:
```shell
// 2> /dev/null \
/*
dependencies="
  dev.zio::zio:1.0.4.1
  org.jsoup:jsoup:jar:1.13.1
"
source $(curl -sL git.io/boot-tsk | sh)
run
exit
*/
```

Please notice, that newlines are also whitespace characters and they let you conveniently put the individual coordinates into separate lines.
Also, that the whole preamble is run by shell so you may take advantage of variable substitution rules if necessary.

### Private repositories

You can use libraries from any maven repository, including your company-internal one, by setting the <a href="#var_repositories"> `repositories` </a> variable to an appropriate value. Multiple repository URLs can be separated by whitespace, for example:
```shell
repositories="
  http://dl.bintray.com/hseeberger/maven
  https://nexus.mycompany.com/repository/maven
"
```

### Repository credentials

Sometimes maven repositories (especially the internal company ones) enforce authentication in order to access the libraries.
Please use the `COURSIER_CREDENTIALS` variable in the way described by <a href="https://get-coursier.io/docs/other-credentials">documentation of Coursier</a> (which powers TSK).
You can use the <a href="#var_COURSIER_OPTS"> `COURSIER_OPTS` variable</a> to set them:
```shell
export COURSIER_CREDENTIALS="artifacts.foo.com(the realm) alex:my-pass"
```
