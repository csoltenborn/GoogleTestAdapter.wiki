1. Change version in *appveyor.yml* (e.g., 1.0.2)
1. Change version in *README.md*
1. Commit and push
1. Create lightweight tag on the the master branch commit named with version v1.0.2 (see [this explanation](http://help.appveyor.com/discussions/problems/3960-build-on-tag-wrongly-thinks-its-on-a-different-branch-than-master))
  * SourceTree: Check "Lightweight tag" at advanced tag options
  * TODO cmd
  * TODO VS
1. Wait for AppVeyor build to finish (which publishes a release to GitHub)
1. Create release notes on GitHub
1. Publish release on GitHub
1. Download resulting vsix file
1. Upload vsix file on VS Gallery