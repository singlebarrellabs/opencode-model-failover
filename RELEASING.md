# Releasing

All publishing happens in GitHub Actions via npm trusted publishing (OpenID
Connect, OIDC, provenance). Never publish from a local shell.

`.github/workflows/ci.yml` is the single workflow file (npm allows one trusted
publisher per package; the workflow filename must stay `ci.yml`):

- `test`: lint and plugin tests on `main` and pull requests (Node 24).
- Push to `main`: the `publish` job publishes the next patch to `latest`,
  pushes a `vX.Y.Z` tag, and opens a GitHub release. The version is the highest
  of the newest stable `vX.Y.Z` tag and the registry's `latest`, plus a patch,
  so repeated merges never collide; an intentional minor/major bump in
  `package.json` is honored. A publish that hits `E409` bumps a patch and
  retries (bounded), because the registry read can lag a fresh publish.
- Tag `v*-beta*`: the `publish` job publishes `beta` plus a prerelease GitHub
  release.
- Every pull request push: the `prerelease` job publishes
  `<version>-beta.<run_number>` to `beta` (same-repo, non-draft, non-dependabot
  pull requests; re-runs deduped).
- Manual dispatch: next `-beta.X` staging publish from `main`, no git change.

One-time bootstrap: npm cannot attach a trusted publisher to a package that
does not exist yet, so `opencode-model-failover` must be published once by hand
before the workflow can publish. Then configure the trusted publisher on
npmjs.com: repository `singlebarrellabs/opencode-model-failover`, workflow
filename `ci.yml`, and tick **Allow `npm publish`**. A trusted publisher created
after Sep 03 2026 is stage-only by default, and stage-only sends CI publishes to
the staging area to wait for a two-factor authentication (2FA) approval instead
of going live. A new config must also complete its first successful publish
within 2 days or it expires.
