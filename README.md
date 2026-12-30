# .github

Shared defaults for the repositories of [Brun Network](https://github.com/brun-network).

- **Community files.** `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, the pull request template and the issue forms apply to every repository that does not have its own. A license cannot be shared this way.
- **Workflows for libraries.** [`library-check`](.github/workflows/library-check.yml), [`library-commits`](.github/workflows/library-commits.yml), [`library-description`](.github/workflows/library-description.yml) and [`library-publish`](.github/workflows/library-publish.yml) are called by each library. A change merged here reaches all of them on their next run, so test it on one library first.

New libraries start from [library-template](https://github.com/brun-network/library-template) (private).

## Calling the workflows

```yaml
jobs:
  check:
    uses: brun-network/.github/.github/workflows/library-check.yml@main
    with:
      setup: npx playwright install --with-deps chromium # optional, runs after npm ci
```

| Workflow | Expects in the library |
| --- | --- |
| `library-check` | `npm run check` |
| `library-commits` | `scripts/check-commits.js` and `scripts/release.js --check`, called on pull requests and on pushes to the default branch |
| `library-description` | nothing, called on pull requests with `permissions: pull-requests: write`. It removes the signature of Claude from their description |
| `library-publish` | `npm run check`, `npm run release -- --notes`, called from a file named `publish.yml` on every push to the default branch |

`library-publish` publishes the version merged on the default branch, and pushes only its tag. It does nothing while the package is private or not on npm yet.

npm checks the name of the calling file, so the trusted publisher of each package names `publish.yml`, not `library-publish.yml`.
