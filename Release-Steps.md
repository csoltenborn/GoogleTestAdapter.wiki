Releases are created from master branch. A commit results in a release deployed on GitHub if that commit is tagged. To produce a release, follow the steps below.

1. Change version in *appveyor.yml* (e.g., 1.0.2)
1. Change version in *README.md*
1. Commit and push
1. Create lightweight tag on the the master branch commit named v1.0.2 (see [this explanation](http://help.appveyor.com/discussions/problems/3960-build-on-tag-wrongly-thinks-its-on-a-different-branch-than-master))
  * SourceTree: Check "Lightweight tag" at advanced tag options
1. Wait for AppVeyor build to finish (which deploys the release to GitHub)
1. Create release notes on GitHub
1. Publish release on GitHub
1. Download resulting vsix file
1. Upload vsix file at VS Gallery
1. If necessary: update description at VS Gallery