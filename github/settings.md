# GitHub repository settings

Apply these after creating the repo. Most can be set with `gh` (shown inline).

## Basics

- **Default branch**: `main`.
- **License**: MIT, copyright "User Name" (see the repo root `LICENSE`).
- **Description + homepage**: set the one-line description and `https://username.com/<project>/` if there's a docs site.
- **Topics**: add relevant topics (`bun`, `typescript`, `cli`, etc.).

```bash
gh repo edit --default-branch main \
  --description "..." --homepage "https://username.com/<project>/" \
  --add-topic bun --add-topic typescript
```

## Features

- **Disable Projects** — unused; keep the repo surface minimal.

```bash
gh repo edit --enable-projects=false
```

## Merge settings

- **Allow squash merging** — default. Disable merge commits and rebase merging.
- **Auto-delete head branches** after merge.
- **Always suggest updating pull request branches** — surfaces the "Update branch" button so PRs merge against a fresh `main`.
- Default squash commit message = PR title + description.

```bash
gh repo edit \
  --enable-squash-merge --enable-merge-commit=false --enable-rebase-merge=false \
  --delete-branch-on-merge --allow-update-branch
```

## Actions & publishing

- **Workflow permissions**: allow GitHub Actions to create and approve pull
  requests, or the release workflow can't open Tegami's "Version Packages" PR.
  Keep the default token read-only; each workflow asks for the write
  permissions it needs. Agents: set it with `gh` (in the UI: Settings → Actions
  → General → Workflow permissions), then read it back to confirm:

  ```bash
  gh api -X PUT repos/<owner>/<repo>/actions/permissions/workflow \
    -f default_workflow_permissions=read -F can_approve_pull_request_reviews=true
  gh api repos/<owner>/<repo>/actions/permissions/workflow
  # {"default_workflow_permissions":"read","can_approve_pull_request_reviews":true}
  ```

  In an organization, the org's Actions settings must allow it first. If the
  call is refused, report it as one for the user's hand.
- **npm trusted publishing**: trust this repo's `release.yml` to publish the
  package. No `NPM_TOKEN` secret needed — `id-token: write` handles OIDC. One
  command per published package; it asks for the npm one-time code, so hand it to
  the user to run rather than running it yourself:

  ```bash
  npm trust github <package> --file release.yml --repo <owner>/<repo> --allow-publish --allow-stage-publish
  npm trust list <package>   # confirm: repository <owner>/<repo>, permissions publish, stage publish
  ```

  Then, on npmjs.com, open the package's Settings → Trusted publishing and tick
  **Allow npm dist-tag** on that publisher. It's off by default, and the CLI has
  no flag for it. Tegami moves `latest` with `npm dist-tag add`.

  The package has to exist on npm already; for a new name, publish a placeholder
  version first.
- **crates.io trusted publishing** (repos that also publish crates, with
  [`ci/release-cargo.yml`](../ci/release-cargo.yml)): on crates.io, each crate's
  Settings → Trusted Publishing → add a GitHub publisher: owner `<owner>`, repository
  `<repo>`, workflow `release.yml`. No `CARGO_REGISTRY_TOKEN` secret; the workflow
  exchanges its OIDC token with `rust-lang/crates-io-auth-action`. A crate must exist
  first, so its first version is published by hand
  ([`ci/README.md`](../ci/README.md#first-release)). Hand both steps to the user.
- For docs sites: Settings → Pages → source = GitHub Actions.
