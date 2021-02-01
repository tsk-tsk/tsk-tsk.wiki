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
equivalently. You can also take advantage of the fact, that everything up to (and including) the `run` invocation is
shell script, so without the double-quotes things are evaluated according to shell rules. Say you've got a library with
multiple components, sharing a single version. You may define it as a separate variable and refer to it within another
expression:
```shell
sttp_version=2.2.6
dependencies="
  com.softwaremill.sttp.client::core:$sttp_version
  com.softwaremill.sttp.client::circe:$sttp_version
  io.circe::circe-generic:0.12.3"
```

Variable | Default |Description
---------|---------|-----------
| <p name="var_scala_version"> **scala_version** </p> | 2.12.12 | version of Scala to be used in compilation and in resolution of libraries (in order to translate `group::artifact:version` to `group:artifact_scalamajordotminorversion:version`)
| <p name="var_sources"> sources </p> |  | Additional Scala source files (and directories) that the script uses (and therefore need to be compiled together with it). List of file/directory names, may also contain shell glob patterns. Example: `lib/*.scala`
| <p name="var_dependencies"> **dependencies** </p> | | dependency list specification in format used by [Coursier](https://get-coursier.io/) (`group::artifact:version` or `group:artifact_scalamajordotminorversion:version`) separated by whitespace, including newlines. Example: `'com.typesafe.play::play-json:2.8.2 org.tpolecat::doobie-core:0.9.0'`
| <p name="var_repositories"> repositories </p> | | list of custom artifact repository URLs, which are used in dependency resolution for artifacts that can't be found in the [well-known](https://get-coursier.io/docs/other-repositories) public maven repositories (which are being used always by default). A whitespace (including newline) separated list of URLs. The values listed here are passed to `-r` option of Coursier ([see here for more information](https://get-coursier.io/docs/other-repositories))
| <p name="var_forced_versions"> forced_versions </p> | | list of artifacts in explicitly stated versions that are to be used instead of the results of the automatic dependency resolution process. Commonly used when you depend on an older version of a library and the newer version is not backward compatible but some of the other dependencies pulls it in transitively. In `group::artifact:version` format (list separated by whitespace, including newlines) as the values are passed to the `--force-version` option of Coursier.
| <p name="var_exclusions"> exclusions </p> | | List of excluded artifacts in format: `organization:name` (note, *no version* here). The list needs to be separated by whitespace including newlines. Used in cases the artifact resolution process transitively pulls in something that you don't want. Internally the entries are transformed into Coursier's option: `--exclude`.
| <p name="var_main_class"> main_class </p> | | name of the main class (script entrypoint). If not given it's assumed to be `package.name.ScriptFileNameWithoutScalaExtension`, where `package.name` is the name used in the first `package` declaration found in the file (in other words, you can rely on the default if you name your main class the same as the script file and ensure it has a `main` method, either directly or inherited/mixed-in from something like [`App`](https://www.scala-lang.org/api/current/scala/App.html))
| <p name="var_coursier_version"> coursier_version </p> | `v2.0.8` | version of [Coursier](https://get-coursier.io/), the workhorse for JVM and library fetching
| <p name="var_bloop_version"> bloop_version </p> | `2.12:1.4.6` | version of [Bloop](https://scalacenter.github.io/bloop/) which is used to compile the Scala classes
| <p name="var_java_version"> java_version </p> | `8` | version of Java Virtual Machine to be used by Bloop and for running of your script. Values passed here are interpreted by Coursier and you may refer [its documentation](https://get-coursier.io/docs/cli-java.html#managed-jvms) to see what is supported.
| <p name="var_java_alpine"> java_alpine </p> | `openjdk8-jre` | version of Java used at Alpine in order to bootstrap Coursier (because Coursier binary can't be used on that system, for it is linked against a different libc)
| <p name="var_COURSIER_OPTS"> COURSIER_OPTS </p> | | options passed to the Coursier binary. Typically you put [network proxy](https://get-coursier.io/docs/other-proxy.html#cli) and private repository [credentials configuration](https://get-coursier.io/docs/other-credentials) here.
| <p name="var_JAVA_OPTS"> JAVA_OPTS </p> | | options passed to the JVM invocation when the compiled program is being run. A good place to set memory limits.
| <p name="var_verbose"> verbose </p> | `just_progress` | set `true` for more insight into what happens in the background (written to standard error stream), `false` to only see fatal errors. In case of serious troubles, in addition to `verbose=true` also add `set -x` in a separate line. The default is `just_progress` which only shows progress of actions that can take more time.




There is also one variable which is read by TSK bootstrap script (boot-tsk) rather than by TSK itself, but it is necessary for scripts
that are meant to be able to work completely offline.


Variable | Default |Description
---------|---------|-----------
| <p name="var_tsk_version"> **tsk_version** / **v** </p> | trunk | version of TSK to be used. The boostrap will get the TSK script from disk if it exists in the given version, unless the version is `trunk`. The `trunk` version is treated like `latest`/`SNAPSHOT` - every run fetches it from GitHub anew. That may make sense if you want to always be able to use the latest features and bugfixes but might also introduce regressions and reliance on the network and GitHub being up, so for production use it is recommended to set the variable to a fixed version (name of a [git tag in TSK GitHub repository](https://github.com/tsk-tsk/tsk-tsk/tags)).