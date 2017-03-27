### Project setup
* Google Test projects are difficult to set up
  * What about *New project -> Google Test*?
* Code in executables is difficult to test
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