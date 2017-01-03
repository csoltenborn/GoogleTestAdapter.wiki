Releases are created from master branch. A commit results in a release deployed on GitHub if that commit is tagged in [a certain way](http://help.appveyor.com/discussions/problems/3960-build-on-tag-wrongly-thinks-its-on-a-different-branch-than-master):
* The tag needs to be [lightweight](https://git-scm.com/book/en/v2/Git-Basics-Tagging#Lightweight-Tags)
* The tag needs to point at the same commit as the `master` branch 

To produce a release, follow the steps below.

1. Change version in *appveyor.yml*, *VSPackage.nuspec*, and *README.md* (e.g., 1.0.2)
1. Add release notes file to *VsPackage/Resources/ReleaseNotes* if it does not yet exist 
  * For the links to work on both GitHub and in our release notes dialog, make sure to only use *absolute* links (e.g. `[#48](https://github.com/csoltenborn/GoogleTestAdapter/issues/48)` instead of `#48`)
1. Add version and date to *VsPackage/ReleaseNotes/History.cs*
1. Commit
1. Create tag as described above with name `v1.0.2`
  * SourceTree: Check "Lightweight tag" at advanced tag options
  * Console: `git tag v1.0.2`
1. Push master branch with tag
  * SourceTree: Check "Push all tags" at push dialog
1. Wait for AppVeyor build to finish (which deploys the release to GitHub)
1. Check release on GitHub, publish release if everything is fine
1. Download resulting vsix file and upload it to the VS Gallery
1. If necessary: update description at VS Gallery

After pushing, `README.md` points to a not yet existing release - make sure to finish the rest of the process asap.