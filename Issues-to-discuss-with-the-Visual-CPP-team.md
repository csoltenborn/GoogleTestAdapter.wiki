Microsoft has reached out to us for the sake of discussing ways to improve Google Test support based on our adapter. The following points are to be discussed with the Visual C++ team.

### Improving the user experience
* make it easy to launch test executables exactly as if they were launched with "F5"
  * e.g., DLLs configured through *Project -> Properties -> Linker -> Input -> Additional Dependencies* have to be added through our *PATH extension* option
  * e.g., working directory for running tests
  * e.g., contents of $(Macros) for command line parameters
  * access to project settings of test executable is difficult (and thus we don't do it)
* On VS2017, Google Test projects need to be built with VS setting *Linker -> Debugging -> Generate debug info* set to `/DEBUG:FULL` to receive test locations
  * Reason: DIA library does not support enumeration of global symbols with partial PDBs
  * https://developercommunity.visualstudio.com/content/problem/4631/dia-sdk-still-doesnt-support-debugfastlink.html
* It would be extremely nice to be able to execute tests from the test code
  * Think ReSharper C#
  * We haven't done anything with respect to this since it appears to be rather complex
    * Parsing C++ code
    * Enhancing the editor
    * Maybe not possible at all
      * Hollywood principle: Test framework calls us, we can't call the test framework
* Google Test projects are difficult to set up
  * What about *New project -> Google Test*?
  * What about *New C++ item -> Google Test Class*?
    * Or *New C++ item -> [[Type] Parameterized|Fixture] Google Test [with support for traits]*?
* Extend support for parameterized / data driven tests

### Improving the test adapter developer experience
* Provide "support" for authors of test adapters
  * E.g., we haven't yet figured out why our adapter doesn't work with *Run after build*
  * E.g., our adapter used to not receive *Test run canceled* events, and we don't know how we fixed this
  * A dedicated place to ask questions such as those would be nice
  * Could also make sure that issues such as [this one](https://connect.microsoft.com/VisualStudio/feedback/details/2288116/te-processhost-managed-exe-drops-some-test-results-when-reported-too-fast) (link broken :-) ) would be taken more seriously by MS
    * We spent quite a bit of time on this bug (including decompiling, providing sample solution, description of bug fix) and were rather annoyed about it being closed
  * DIA library is difficult to access
    * TODO
  * our "multi-version" support for test adapter framework is fragile / not future proof
* Provide Azure resources to enable us to implement real end-to-end tests (maybe even UI tests)
  * Most quality issues arise from VS integration, which is pretty hard to test
  * Is it possible to use coded UI tests against VS experimental instances? If yes: Provide appropirate VS licenses :-)
* make output streams available (also when debugging)
  * `LaunchProcessWithDebuggerAttached()` returns id of running process => no way to access process output
* Provide certificate for signing VSIX
  * No one has requested this - might still give users a slightly better installation experience


### Stuff to be covered by the blog entry
* Options
  * Print test output
  * Additional test execution parameters
  * Kill processes on cancel
  * PATH extension
  * Regex for test discovery
  * Parallel test execution
  * Debug mode (in case of problems)
* Traits support
  * With custom macros
  * With regexes in options
* Toolbar
* Google Test
  * Option *Break on failure*
  * Option *Catch exceptions*
  * Different test types?
    * Simple tests
    * Tests with fixtures
    * Parameterized tests
    * Type parameterized tests
* Pointer to our *SampleTests* solution?
  * Certainly needs some cleanup, but covers most functionality of Google Test/Google Test Adapter


### Old stuff
* code completion doesn't alway work
  * how to reproduce:
    * create new class, compile
    * create test referencing class => no code completion
    * compile test => code completion
  * might be settings and installation specific, though (reproducable and minimal example needed): user... 
    * uses VisualAssist
    * deactivated *background compilation*
    * deactivated some IntelliSense settings
  * Investigation has revealed that Visual Assist is probably the reason
    * IntelliSense is deactivated
    * command completion works within productivity code (as long as VA is activated)
    * the fact that our user doesn't have problems after compiling the test for the first time might imply that VA has issues with macros
      * might be a good idea to contact VA support about this
    * therefore we will not discuss this on monday
* Provide ways to adjust test explorer GUI
  * E.g., parallel test execution has not been supported before VS2015.1, so we rolled our own support, but the (non-functional) *Parallel test execution* button is confusing for our users

### Project setup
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