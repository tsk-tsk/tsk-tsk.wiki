# Introduction

TSK - The Scripting Kit aims to deliver the best possible experience of writing scripts in Scala.
It tries to combine the quick turnaround and zero-dependency approach of the Unix shell with the compile-time safety,
modern functional programming features and rich library ecosystem of Scala.

This page will explain to you the basics of TSK so you become comfortable with editing the scripts;
it will then demo the essential features of TSK, notably libraries and repositories, so your scripts can take full advantage of the rich Scala ecosystem.

---

# TSK Basics

If you are like me, you will want to comprehend how things will work before running them.
This section aims to give you the basic understanding of how TSK works:
- <a href="#anatomy-of-a-tsk-powered-script">what goes into a script</a>
- <a href="#runtime-overview">what happens at the run time</a>
- and <a href="#resource-aftermath">what resources are used</a>

Later sections refer to the information presented here.

If you are more into live experiments, that's fine! Feel free to skip straight to the <a href="#features">TSK features</a> or simply check out the [examples](https://github.com/tsk-tsk/tsk-tsk/tree/trunk/examples), that you can run, tweak and check the results.

## Anatomy of a TSK-powered script

Let's recall the URLGrep script presented in the [README](https://github.com/tsk-tsk/tsk-tsk/blob/trunk/README.md#example):
```scala
// 2> /dev/null; . $(curl -sL https://git.io/boot-tsk | sh); run; exit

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

Leaving stylistic choices aside, it is a syntactically valid Scala source file. One detail that stands out, in particular, is the first line.
Formally it is a Scala line comment (`// any sequence of characters up to end of line` syntax) - so Scala compiler ignores it anyway -
but usually, comments are intended to contain some helper information for humans. However, in TSK-powered scripts, the first line(s) are meant to be executed by a Unix shell. These lines are called TSK preamble.

So the high-level anatomy of a script powered by TSK is:
- TSK preamble (shell commands disguised as Scala comment)
- Scala source code

Let's discuss both!

### TSK preamble

Unlike Scala, a Unix shell does not treat lines starting with `//` as comments (shell comments begin with `#`).
For a Unix shell, the TSK preamble is simply a sequence of instructions to execute.
Look how would the shell syntax highlighting work for that line:
```shell
// 2> /dev/null; . $(curl -sL https://git.io/boot-tsk | sh); run; exit
```
Suddenly the grey comment is full of colors! What are the instructions about then? Let's discuss them one by one.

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

From the shell's point of view, it's an invalid instruction - technically, it attempts to execute a program specified by a path (`//`).
The path doesn't lead to any executable file but leads to a directory - to the root directory (`/`), as slashes at the end of a path
get ignored. Shell detects the problem and reports it dutifully, but we suppress the error messages (`bash: //: Is a directory`) by redirecting them to `/dev/null`.

How is the error not stopping the shell from executing past that point? Well, by default, shells don't stop on an error :smiley: -
TSK leverages that quirk to combine two different syntaxes in one file harmoniously.

The more potent form of the pacifier leverages the [shell line-continuation character (`\` at the end of the line)](https://www.gnu.org/software/bash/manual/html_node/Escape-Character.html#Escape-Character) and the fact that `/*` marks the beginning of a Scala block comment.
Thanks to it, you no longer need to cram all shell instructions in a single line, which comes in handy if you want to use external libraries.
Here is how the URLGrep's preamble would look with the powerful compiler pacifier:
```shell
// 2> /dev/null \
/*
. $(curl -sL https://git.io/boot-tsk | sh)
run
exit
*/
```
Note that the shell won't execute the last line (closing of Scala block comment - `*/`) because the `exit` comes first.

</details>

#### TSK functions import

```shell
. $(curl -sL https://git.io/boot-tsk | sh)
```

<details><summary>Ensures that TSK is installed and makes its definitions available in the current scope. (<i>click to expand</i>)</summary>

The shell construct `command_one $(command_two)` runs the `command_two` and passes its output as an argument to the `command_one` invocation.
So, in this case, the `curl -sL https://git.io/boot-tsk | sh` command is being run first: `curl` downloads `boot-tsk` (the TSK bootloader script) and pipes it to the shell for evaluation.
The bootloader installs the actual TSK and outputs the path to it.
The path to TSK gets passed to the `.` (source) command, which evaluates it, so all TSK definitions (most notably the `run` function)
end up in the current scope and can be called later.
</details>

#### TSK execution

```shell
run
```

<details><summary>Ensures that all required dependencies are downloaded, sources are compiled, runs the Scala program and exits the script.(<i>click to expand</i>)</summary>
Here is where most of TSK action takes place. Various aspects of the runtime behavior are controllable by TSK environment variables that you can set earlier in the TSK preamble. The most important of these variables is `dependencies`, which enumerates libraries that the script will use. The full reference of variables is available <a href="https://github.com/tsk-tsk/tsk-tsk/wiki/Variable-reference">here</a>).
</details>

#### Last-resort exit

```shell
exit
```

<details><summary>Makes sure that the shell never tries to execute Scala code. (<i>click to expand</i>)</summary>

There will be situations in which TSK is neither available locally nor obtainable from the internet. Because of a temporary network failure, for example.
In these scenarios, the `.` (source) step will fail, `run` function will have no chance to exit the script because it won't even be defined.
The explicit `exit` at the end of the TSK preamble is the last-resort protection from shell trying to execute the Scala code mindlessly -
and with potential harm! :fearful: Remember that (by default) shells simply carry on and don't exit on failure.
</details>

### Scala source code

Just some valid Scala syntax, plain and simple. If it's boring, then that is by design, sorry! :smile: No extraordinary constructs, no magic,
nothing that wouldn't be supported (or understood) by the existing Scala tooling. You can use all Scala constructs you would typically use
in your Scala programs, but mind that Scala compiler plugins (like the [Kind Projector](https://github.com/typelevel/kind-projector)) are not supported currently and possibly neither in the future. The goal of TSK is to help you kick-start a thing and to help you migrate
to a full-blown (SBT / Mill) project when you need it, but not to try to replace the build tools.

## Runtime overview

Because one can run a TSK-powered script even on some pretty minimal systems (as long they contain shell and `curl` / `wget`),
quite a lot may be happening during a script run (during the first run in particular).

Below is what is going to happen if you run the [example from README](https://github.com/tsk-tsk/tsk-tsk/blob/trunk/README.md#example)
on a fresh Fedora Docker image. I'll be marking the steps with:
- a single asterisk (*), meaning that TSK will cache the results of that step on the disk and skip it during the subsequent runs if nothing changed.
- a double asterisk (**), meaning that you can make the step cacheable with a simple preamble tweak (described later)

Without further ado, here's what happens when you run `./URLGrep.scala`:
- the shell sees the Scala compiler pacifier (e.g. `//`), reports an error (which gets suppressed), and carries on
- curl downloads the TSK bootloader script (**)
- the TSK bootloader script downloads the actual TSK (**)
- the shell sources the TSK definitions. The sourcing is side-effect-free, but some small programs (like `uname`) still run to detect
the system and what is available already there. Additionally, the script invocation arguments get captured for your convenience,
so you don't need to pass them explicitly to `run` function invocation.
- `run` invocation fetches the remaining dependencies, compiles and executes the Scala program using a Java Virtual Machine:
  - [Coursier](https://get-coursier.io/) gets installed (*)
  - [Bloop](https://scalacenter.github.io/bloop/) gets installed using Coursier (*)
  - Bloop configuration gets generated to the `.bloop` directory under the script's base directory (*)
    - all dependencies of the script get downloaded using Coursier (*)
  - Java Virtual Machine gets installed using Coursier (*)
  - Scala code gets compiled using Bloop (results of the compilation land to one of the `.bloop` subdirectories) (*).
  - Java Virtual Machine gets launched to execute the compiled Scala program
- `exit` does *not* get called because the JVM already replaced the script process (via an `exec` call). But in case of TSK download failure, the `run` function would be missing, and `exit` would stop the shell

## Resource aftermath

While TSK feels almost like Bash, it is powered by quite a few dependencies, which must leave their footprint on the executing machine.

### Directories

TSK stores data in the following locations:
- `$HOME/.tsk` - cached versions of TSK (bootstrap and main scripts), Coursier and Bloop
- `$COURSIER_CACHE` (or Coursier's [default](https://get-coursier.io/docs/cache) - `$HOME/.cache/coursier` on Linux) - JVM and libraries
- `<script's base directory>/.bloop` - dynamically generated metadata needed by Bloop to compile the script and by IDEs/editors to support intelligent code edit and navigation features

TSK doesn't offer any automated uninstallation, but deleting the above directories will wipe it out completely. This is also a safe operation
because these directories are only caches for files that are either downloaded or derived from sources, so the worst consequence of deleting
them will be that their regeneration takes some time.

In case you happen to run TSK-powered scripts in a repository that is using Bloop already, be advised that TSK creates a Bloop project named
after the script file name, without `*.scala` extension (for the example from the README, it is `URLGrep`). A conflict will occur if you
name your Bloop project the same, and you might need to delete the `.bloop` directory and rename either the script or the project.
Future versions of TSK will detect and adequately report this situation.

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
Some (typically much smaller) additional space will be consumed by extra libraries used by script and script compilation results.

### Process space

At the moment, every invocation of a TSK-powered script starts Bloop (unless it's running already), which keeps running in the background
to speed up subsequent script compilations (if modified and re-ran).

# Features

## External libraries

Scala and Java's standard libraries are often not good (or fun!) enough to solve a scripting task satisfyingly.
Fortunately, TSK makes it a breeze to use any library, as long as it is published to a maven repository.

### Basics

TSK will download and use all libraries that you specify in the `dependencies` environment variable, which you set in the script's preamble,
at any place before `run`. TSK expects the variable to contain a list of whitespace-separated library coordinates in the format used by Coursier (`groupId::artifactId:version` for Scala libraries or `groupId:artifactId:version` for Java libraries). If you're familiar with SBT,
then you'll recognize that the colon `:` matches the function of SBT's percent `%` character. TSK uses Coursier to fetch all specified libraries along with all their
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
. $(curl -sL git.io/boot-tsk | sh)
run
exit
*/
```

Please notice that newlines are also whitespace characters, and they let you conveniently put the individual coordinates into separate lines.
Also, that it's a shell that runs the whole preamble, so you may take advantage of variable substitution rules if necessary.

### Private repositories

You can use libraries from any maven repository, including your company-internal one, by setting the <a href="#var_repositories"> `repositories` </a> variable to an appropriate value. Multiple repository URLs can be separated by whitespace, for example:
```shell
repositories="
  http://dl.bintray.com/hseeberger/maven
  https://nexus.mycompany.com/repository/maven
"
```

### Repository credentials

Sometimes maven repositories (especially the internal company ones) enforce authentication to access the libraries.
Please use the `COURSIER_CREDENTIALS` variable in the way described by <a href="https://get-coursier.io/docs/other-credentials">documentation of Coursier</a> (which powers TSK).
You can use the <a href="#var_COURSIER_OPTS"> `COURSIER_OPTS` variable</a> to set them:
```shell
export COURSIER_CREDENTIALS="artifacts.foo.com(the realm) alex:my-pass"
```

### Access to external repositories from behind a proxy

You can only access external repositories through a proxy in some corporate environments. In such cases, you may pass the proxy parameters
to TSK using the `COURSIER_OPTS` variable:
```shell
COURSIER_OPTS="-J-Dhttps.proxyHost=… -J-Dhttps.proxyPort=…"
```

### Fine-tuning dependency resolution

When the list of dependencies of your script grows, the exact set of the resolved libraries will often be not what you expect, especially
because of how transitive dependencies work.

When you want to exclude some particular dependency completely, please use the <a href="#var_exclusions">`exclusions` variable</a>.

When you want to force some library to be in a particular version, please use <a href="#var_forced_versions">`forced_versions`</a>.

This will hopefully be all you'll need most of the time, but should you need any more advanced dependency management options,
please keep in mind that TSK will pass everything defined in the <a href="#var_COURSIER_OPTS">`COURSIER_OPTS` variable</a> to Coursier.
So you may use all the options provided to you by that tool (they are sometimes undocumented, but can be seen in the source code: [resolution options](https://github.com/coursier/coursier/blob/master/modules/cli/src/main/scala/coursier/cli/options/ResolutionOptions.scala), [dependency options](https://github.com/coursier/coursier/blob/master/modules/cli/src/main/scala/coursier/cli/options/DependencyOptions.scala)).

## Offline operation

As a general rule, TSK caches all results of its work (like downloaded JVMs, libraries) and reuses them on subsequent runs. Though caching of the TSK scripts themselves (`boot-tsk` and `tsk`) is up to the script's preamble. The preambles of many example scripts don't use caching, so they are shorter (among [other reasons](#why-many-examples-do-not-cache-tsk)). Yet in your scripts you probably want the TSK scripts to be cached too, so the script doesn't re-download TSK on every run. To do so, replace the ["TSK functions import"](#tsk-functions-import) preamble command (`. $(curl -sL https://git.io/boot-tsk | sh)`) with the following commands:
```shell
export v=TSK_VERSION_PLACEHOLDER
. $(b=boot-tsk-$v u=git.io/$b; (cat ~/.tsk/$b || curl -sfL $u || wget -qO - $u) | sh)
```
(replace the `TSK_VERSION_PLACEHOLDER` with the [version of TSK that you want to use](https://github.com/tsk-tsk/tsk-tsk/tags))
### Why many examples do not cache TSK
- the TSK maintainers would need to update the examples with every release - without caching the examples will always use the latest TSK
- a concise preamble may be easier to understand and less intimidating to newcomers (it's easier to do marketing for TSK if you will)
- the overhead for re-downloading of TSK scripts is often negligible (they are two small text files)

# Variable Reference

You can control many aspects of the TSK behavior by setting environment variables.

All variables set before the `run` function invocation will override the defaults.
Whenever a variable is described as a list, then it's a string with whitespace (and/or newline) separated elements, for
example you may declare script dependencies either as `dependencies='foo::bar:1.0.0 baz::quix:0.3.1'` or as:
```shell
dependencies='
  foo::bar:1.0.0
  baz::quix:0.3.1
'
```
equivalently. Recall, everything up to (and including) the `run` invocation is a shell script, so things are evaluated according to shell rules. Say you've got a library with multiple components, sharing a single version.
You may define it as a separate variable and refer to it within another expression:
```shell
sttp_version=2.2.6
dependencies="
  com.softwaremill.sttp.client::core:$sttp_version
  com.softwaremill.sttp.client::circe:$sttp_version
  io.circe::circe-generic:0.12.3"
```

Variable | Default |Description
---------|---------|-----------
| <p name="var_scala_version"> **scala_version** </p> | 2.12.13 | version of Scala to be used in compilation and in resolution of libraries (in order to translate `group::artifact:version` to `group:artifact_scalamajordotminorversion:version`)
| <p name="var_sources"> sources </p> |  | Additional Scala source files (and directories) that the script uses (and therefore need to be compiled together with it). List of file/directory names, may also contain shell glob patterns. Example: `lib/*.scala`
| <p name="var_dependencies"> **dependencies** </p> | | dependency list specification in format used by [Coursier](https://get-coursier.io/) (`group::artifact:version` or `group:artifact_scalamajordotminorversion:version`) separated by whitespace, including newlines. Example: `'com.typesafe.play::play-json:2.8.2 org.tpolecat::doobie-core:0.9.0'`
| <p name="var_repositories"> repositories </p> | | list of custom artifact repository URLs, which are used in dependency resolution for artifacts that can't be found in the [well-known](https://get-coursier.io/docs/other-repositories) public maven repositories (which are being used always by default). A whitespace (including newline) separated list of URLs. The values listed here are passed to `-r` option of Coursier ([see here for more information](https://get-coursier.io/docs/other-repositories))
| <p name="var_forced_versions"> forced_versions </p> | | list of artifacts in explicitly stated versions that are to be used instead of the results of the automatic dependency resolution process. Commonly used when you depend on an older version of a library and the newer version is not backward compatible but some of the other dependencies pulls it in transitively. In `group::artifact:version` format (list separated by whitespace, including newlines) as the values are passed to the `--force-version` option of Coursier.
| <p name="var_exclusions"> exclusions </p> | | List of excluded artifacts in format: `organization:name` (note, *no version* here). The list needs to be separated by whitespace including newlines. Used in cases the artifact resolution process transitively pulls in something that you don't want. Internally the entries are transformed into Coursier's option: `--exclude`.
| <p name="var_main_class"> main_class </p> | | name of the main class (script entrypoint). If not given it's assumed to be `package.name.ScriptFileNameWithoutScalaExtension`, where `package.name` is the name used in the first `package` declaration found in the file (in other words, you can rely on the default if you name your main class the same as the script file and ensure it has a `main` method, either directly or inherited/mixed-in from something like [`App`](https://www.scala-lang.org/api/current/scala/App.html))
| <p name="var_coursier_version"> coursier_version </p> | `v2.0.16` | version of [Coursier](https://get-coursier.io/), the workhorse for JVM and library fetching
| <p name="var_bloop_version"> bloop_version </p> | `2.12:1.4.8` | version of [Bloop](https://scalacenter.github.io/bloop/) which is used to compile the Scala classes
| <p name="var_java_version"> java_version </p> | `system` (or `8` if no JVM installed yet) | version of Java Virtual Machine to be used by Bloop and for running of your script. Values passed here are interpreted by Coursier and you may refer [its documentation](https://get-coursier.io/docs/cli-java.html#managed-jvms) to see what is supported.
| <p name="var_java_alpine"> java_alpine </p> | `openjdk8-jre` | version of Java used at Alpine in order to bootstrap Coursier (because Coursier binary can't be used on that system, for it is linked against a different libc)
| <p name="var_COURSIER_OPTS"> COURSIER_OPTS </p> | | options passed to the Coursier binary. Typically you put [network proxy](https://get-coursier.io/docs/other-proxy.html#cli) and private repository [credentials configuration](https://get-coursier.io/docs/other-credentials) here.
| <p name="var_JAVA_OPTS"> JAVA_OPTS </p> | | options passed to the JVM invocation when the compiled program is being run. A good place to set memory limits.
| <p name="var_verbose"> verbose </p> | `just_progress` | set `true` for more insight into what happens in the background (written to standard error stream), `false` to only see fatal errors. Set `debug` if you are desperate: in addition to logs produced with `verbose=true` it will also run `set -x`, which will cause the shell to output every single command invocation. The default is `just_progress` which only shows progress of actions that can take more time.




There is also one variable that is read by TSK bootstrap script (boot-tsk) rather than by TSK itself, but it is necessary for scripts
that are meant to be able to work completely offline.


Variable | Default |Description
---------|---------|-----------
| <p name="var_tsk_version"> **tsk_version** / **v** </p> | trunk | version of TSK to be used. The bootstrap will get the TSK script from the disk if it exists in the given version unless that version is `trunk`. The `trunk` version is treated like `latest`/`SNAPSHOT` - every run fetches it from GitHub anew. That may make sense if you want to stay on top of the latest features and bug fixes. But might also introduce regressions and reliance on the network and GitHub being up, so for production usage, it is recommended to set the variable to a fixed version (name of a [git tag in TSK GitHub repository](https://github.com/tsk-tsk/tsk-tsk/tags)).

# Limitations, known issues

- fresh Debian and Ubuntu Docker images have neither `wget` nor `curl` so TSK won't work there
- (undocumented currently) script debug mode (`source ~/.tsk/tsk-VERSION Script.scala`) works only with Bash
- TSK doesn't support some shells; known cases are:
    - [Fish](https://fishshell.com/) - because Fish won't let you execute a script that doesn not start with a proper shebang (like `#!/bin/sh`) and shebangs do not enjoy Scala compiler support yet, unfortunately
- [open issues from the bug tracker](https://github.com/tsk-tsk/tsk-tsk/issues?q=is%3Aissue+is%3Aopen+)
- [issues closed with "wont' fix" label](https://github.com/tsk-tsk/tsk-tsk/issues?q=is%3Aclosed+label%3Awontfix+)