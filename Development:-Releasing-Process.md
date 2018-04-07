1. [Draft a new release](https://github.com/pipeseroni/pipes.sh/releases/new)

   Go through commits, issues, and PRs.

1. Update the version strings and dates in

   * `pipes.sh`

   * `pipes.sh.6`

1. Generate HTML manpage:

   1. `make pipes.sh.6.html`
   1. Commit the HTML in `gh-pages` branch
   1. Push the branch

1. Tag release

   1. Use `git tag --annotate vX.Y.Z [commit]` with release note as message
   1. Push the commit and tag

1. Publish release note on GitHub

   The note should be the same as one in annotated tag, but in Markdown and with links to commits, issues, PRs, etc.