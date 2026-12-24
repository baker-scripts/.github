# baker-scripts/.github

Community health files, issue and PR templates, the shared Renovate preset, and a reusable pre-commit workflow for the [baker-scripts](https://github.com/baker-scripts) organization.

GitHub applies `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, and the issue and PR templates to every repository in the organization that does not have its own.

## Renovate preset

`renovate-automerge.json` holds the update rules. Extend it in a repository's `renovate.json`:

```json
{
  "extends": ["config:best-practices", "github>baker-scripts/.github:renovate-automerge"]
}
```

| Update | Behavior |
| --- | --- |
| Minor, patch, digest, and lock file | Merges itself when CI is green |
| Major, GitHub Actions | Merges itself when CI is green |
| Major, everything else | Opens a PR with the `major` and `review-required` labels |
| Major, database server images | Not proposed |

An update waits 3 days after its release date. An update with no release date does not wait. Rules in a repository's own config come after the preset and win.

## Reusable workflow

`.github/workflows/pre-commit.yml` runs `pre-commit run --all-files` on a GitHub-hosted runner.

```yaml
jobs:
  pre-commit:
    uses: baker-scripts/.github/.github/workflows/pre-commit.yml@<full-sha>
```

A push to `main` that passes pre-commit publishes a calendar-version release through [`release-calver.yml`](https://github.com/bakerboy448/.github/blob/main/.github/workflows/release-calver.yml).

## Development

Run `pre-commit install` once per clone. Run the default hooks with `pre-commit run --all-files`, and the pre-push hook with `pre-commit run --all-files --hook-stage pre-push`.
