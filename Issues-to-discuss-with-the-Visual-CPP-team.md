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
* Extend support for parameterized / data driven tests. Current state:
  * One test case per parameterized test case set is reported to VS
  * At test execution time, one test result per parameter value is reported to VS (all test results refer to same test case)
  * Drawback: after test discovery, it is not possible to execute test cases for single parameter values (all or nothing)
* Improve VS integration of test adapters pulled in as NuGet dependency
  * Currently, our users can discover and run tests, but do not have options integration and toolbar
* Contribute more appropriate icons for toolbar
  * Current icons are ok, but do not integrate into VS as nicely as they could
  * We do not have any according skills
* Contribute certificate for signing VSIX
  * Note that no one has requested this - might still give users a slightly better installation experience

### Improving the test adapter developer experience
* Provide "support" for authors of test adapters
  * Example questions we would like to ask/would have asked in the past:
    * We haven't yet figured out why our adapter doesn't work with *Run after build*
    * Our adapter used to not receive *Test run canceled* events, and we don't know how we fixed this
    * DIA library is difficult to access
      * Different DLLs for different VS versions
      * Access via CLSID apparently stopped working with VS2017
      * Would be nice to know how to this "the right way" (and improve user experience by not breaking our adapter that often)
    * Our "multi-version" support for test adapter framework is fragile / not future proof
  * A dedicated place to ask questions such as those would be nice
  * Could also make sure that issues such as [this one](https://connect.microsoft.com/VisualStudio/feedback/details/2288116/te-processhost-managed-exe-drops-some-test-results-when-reported-too-fast) (link broken :-) ) would be taken more seriously by MS
    * We spent quite a bit of time on this bug (including figuring out that it's not our bug, decompiling, providing sample solution, description of bug fix) and were rather annoyed about it being closed
* Provide Azure resources to enable us to implement real end-to-end tests (maybe even UI tests)
  * Most quality issues arise from VS integration, which is pretty hard to test automatically
    * And cumbersome to test manually due to VS versions/editions supported
  * Is it possible to use coded UI tests against VS experimental instances? If yes: Provide appropriate VS licenses :-)
* make output streams available (also when debugging)
  * `IFrameworkHandle.LaunchProcessWithDebuggerAttached()` returns id of running process => no way to access process output (to our knowledge)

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