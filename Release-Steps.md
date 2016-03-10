1. Change version in *appveyor.yml* (e.g., 1.0.2)
1. Change version in *README.md*
1. Commit and push
1. Using the GitHub UI, tag resulting commit with version v1.0.2 (see [this explanation](http://help.appveyor.com/discussions/problems/3960-build-on-tag-wrongly-thinks-its-on-a-different-branch-than-master))
  * This is done by creating and publishing a new release. TODO describe workflow after doing next release
1. Wait for AppVeyor build to finish (which publishes a release to GitHub)
1. Create release notes on GitHub
1. Publish release on GitHub
1. Download resulting vsix file
1. Upload vsix file on VS Gallery