### Project setup
* Google Test projects are difficult to set up
  * What about *New project -> Google Test*?
  * What about *New C++ item -> Google Test Class*
    * Or *New C++ item -> [[Type] Parameterized|Fixture] Google Test [with support for traits]*?
* Code within executables is difficult to test
  * pre-build step of test project: create `.lib` file from `.exe` file
  * can be avoided by creating minimal `.exe` project, but this can be cumbersome for large legacy projects - therefore:
    * better way to do this?
    * can VS make this easier?
* Test projects can not reference other test projects
  * since Google Test creates executables
  * probably not a bug, but a feature - anyways: 
    * better way to do this?
    * can VS make this easier?

### Coding of tests
* code completion doesn't alway work
  * how to reproduce:
    * create new class, compile
    * create test referencing class => no code completion
    * compile test => code completion
  * might be settings and installation specific, though (reproducable and minimal example needed): user... 
    * uses VisualAssist
    * deactivated *background compilation*
    * deactivated some IntelliSense settings

### Test execution
* nothing so far :-)

### Test adapter development
* make output streams available (also when debugging)
  * `LaunchProcessWithDebuggerAttached()` returns id of running process => no way to access process output
* make it easy to launch test executables exactly as if they were launched with "F5"
  * e.g., DLLs configured through *Project -> Properties -> Linker -> Input -> Additional Dependencies* have to be added through our *PATH extension* option
  * access to project settings of test executable is difficult (and thus we don't do it)
* Provide "support" for authors of test adapters
  * E.g., we haven't yet figured out why our adapter doesn't work with *Run after build*
  * E.g., our adapter used to not receive *Test run canceled* events, and we don't know how we fixed this
  * A dedicated place to ask questions such as those would be nice