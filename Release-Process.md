# How to release a new version of Magritte

Releasing a new version of Magritte is a multi-step process mostly run on CI:

1. On your development machine, use `just bump-vers` to update the version numbers of all projects in the monorepo
  - Specify no arguments or specify `--patch` if the new version contains only bug fixes
  - Specify `--minor` if the new version contains backwards compatible minor new functionality
  - Specify `--major` if the new version contains breaking changes or major new functionality
2. Commit and push the updated version numbers
3. [Create a new release](https://github.com/magritte-project/magritte/releases/new)
  - Create a new tag
  - Name the tag after the new version, e.g. `v0.3.2`
  - Fill in the release notes
4. Wait for the release workflow to start on github
5. Approve the pending publish to PyPI step
6. Approve the pending publish to NPM step
7. Approve the staged packages on [npmjs.com](https://www.npmjs.com/)