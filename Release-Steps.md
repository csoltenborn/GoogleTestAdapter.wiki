1. Change version in *appveyor.yml* (e.g., 1.0.2)
1. Change version in *README.md*
1. Commit
1. Tag resulting commit with version (v1.0.2)
1. Push using `git push --follow-tags`
1. Wait for AppVeyor build to finish (which publishes a release to GitHub)
1. Create release notes on GitHub
1. Publish release on GitHub
1. Download resulting vsix file
1. Upload vsix file on VS Gallery