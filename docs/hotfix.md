# Hotfix flow

Tokens has one long-lived branch, `main`. There is no `develop`. Every merge to
`main` can become a release, so a hotfix is an ordinary pull request.

## Ship a hotfix

1. Branch from the latest `main`: `git switch -c <issue>-<slug> origin/main`.
2. Make the fix and run `npm run build`. It runs the token shape assertion.
3. Open a pull request to `main`. The `build` check must pass and one reviewer
   must approve.
4. Merge. The
   [Generate Tokens on Input](../.github/workflows/generate-tokens-on-input.yml)
   workflow builds, commits `build/`, and cuts the release with semantic-release.
   Use a `fix:` commit for a patch release.
5. Update the consumers in order: component-library-twig, atomic, then
   yalesites-project (`npm update @yalesites-org/tokens` where it applies).

## When a merge does not release

The release workflow runs on push to `main` only when one of these changes:
`tokens/**/*.json`, `tokens/**/*.yml`, `sd.config.js`, `scripts/**`,
`package.json` or `package-lock.json`. A fix that touches only other files, such
as a doc or a workflow, does not release. If you need a release anyway, run it
by hand:

1. Open Actions, then Generate Tokens on Input.
2. Choose Run workflow, with branch `main`.
3. Wait for the run to finish and confirm the new release appears under
   Releases.

The job refuses to run from any branch other than `main`.

## Concurrent merges

Releases run one at a time (a concurrency group queues them) and always build
the latest `main`. If two pull requests merge close together, both releases run
in order; check that each produced a version.

## Next-major work

See [Next-major work](../README.md#next-major-work). Do not merge unfinished
major-version work to `main`.

## Cross-repo runbook

Tokens is one step in a hotfix that spans four repos. The cross-repo runbook is
tracked in
[yalesites-org/YaleSites-Internal#2477](https://github.com/yalesites-org/YaleSites-Internal/issues/2477),
under the epic
[#2473](https://github.com/yalesites-org/YaleSites-Internal/issues/2473). Replace
this link with the runbook once it is published.
