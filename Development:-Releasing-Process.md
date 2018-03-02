1. [Draft a new release](https://github.com/pipeseroni/pipes.sh/releases/new)

   Go through commits, issues, and PRs.

1. Update the version strings and dates in

   * `pipes.sh`

   * `pipes.sh.6`

1. Generate HTML manpage:

   1. `make pipes.sh.6.html`
   1. Commit the HTML in `gh-pages` branch
   1. Push the branch

1. Final steps, two ways to do:

   * Tag and push

     1. Tag version in format of `vX.Y.Z`
     1. Push the commit and tag
     1. Publish the release note

   * Push and tag in Release

     1. Push `master` branch
     1. Publish the release note with new tag