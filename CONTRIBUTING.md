# Contributing

Thanks for helping. Issues and pull requests are welcome, in English.

These rules are shared by every library. A repository with its own `CONTRIBUTING.md` follows that one.

## Setup

Node 22.18 or later.

```sh
npm install
npm test        # unit tests, straight on the TypeScript sources
npm run check   # typecheck, tests, build, package lint (publint, arethetypeswrong)
```

## Ground rules

- **No runtime dependency**, unless the readme says why.
- **What must not break has a test.** A fix comes with the test that would have caught it.

## Commits

Conventional commits: `type(scope): what changed`, imperative, lowercase, no period (`feat(vue): add a prop`). Types: feat, fix, perf, refactor, docs, test, build, ci, chore. A breaking change takes a `!` before the colon (`feat(vue)!: …`).

One logical change per commit, with a body only to explain why. No AI signature: no `Co-Authored-By: Claude`, no `Claude-Session`, no "Generated with Claude Code".

The next version is read from these messages, so CI checks the new commits of every pull request, title included, and of every push to the default branch.

## Branches

A branch is named like a commit: `type/short-summary`, lowercase with hyphens, with the same types and no mention of Claude (`feat/quality-settings`). CI checks the name on every pull request.

## Pull requests

One subject per pull request, on a branch of its own. The title is a conventional commit. The body says what changes for users, what was tested, and what was not.

A change that users can notice adds a line to the `Unreleased` section of `CHANGELOG.md`, in the same pull request.

## Merging

Every change goes through a pull request, and is merged with a merge commit once CI is green. No review is required: what must not break has a test.

A merged branch is deleted at once, on GitHub and locally. Only the branches of work in progress stay.

## Releases

Maintainers only. Versions follow [Semantic Versioning](https://semver.org):

| Commits since the last version | In `0.x` | From `1.0.0` |
| --- | --- | --- |
| `fix`, `perf` | patch | patch |
| `feat` | minor | minor |
| `!` or `BREAKING CHANGE:` | minor | major |
| `refactor`, `docs`, `test`, `build`, `ci`, `chore` | no release | no release |

To release, run the `Publish` workflow (`Actions` > `Publish` > `Run workflow`) on the default branch. It picks the version, dates the changelog, tests, pushes the `chore(release): vX.Y.Z` commit and its tag, publishes to npm with provenance and creates the GitHub release. Choose `major` instead of `auto` to go to `1.0.0`. If npm fails, run it again: it publishes the version already tagged.

`npm run release -- --dry-run` shows the next version and its notes without changing anything.

### The first release

npm accepts a trusted publisher only on a package that already exists, so the first version is published from a computer, on an up-to-date default branch:

```sh
npm login
npm ci
npm run release
npm run check
npm publish --access public
git push --follow-tags
npx npm@latest trust github <package> --repo brun-network/<repository> --file publish.yml --allow-publish
```

npm drops a trusted publisher that has not published anything within two days, so run the last command shortly before the second release.
