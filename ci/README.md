# CI & release workflows

Drop the workflows into `.github/workflows/` and [`tegami.mts`](tegami.mts) into `scripts/`. All jobs run on Bun via `oven-sh/setup-bun@v2`, and actions use the latest major (`checkout@v7`, `setup-node@v7`, `upload-artifact@v7`, `download-artifact@v8`). Bump them when a new major ships. Only `release.yml` sets up Node, because Tegami publishes through the `npm` CLI for trusted publishing (OIDC).

| File | Trigger | Purpose |
| --- | --- | --- |
| [`ci.yml`](ci.yml) | push / PR to `main`, manual | Lint + format check, type check (`bun check`), test (add a build step for publishable packages). |
| [`release.yml`](release.yml) | push to `main` | [Tegami](https://tegami.fuma-nama.dev): opens a "Version Packages" PR when changelogs are pending, otherwise publishes. Uses npm trusted publishing (OIDC) — no `NPM_TOKEN`. |
| [`release-cargo.yml`](release-cargo.yml) | push to `main` | `release.yml` for a repo that also publishes Rust crates: adds the Rust toolchain and a crates.io token from trusted publishing. Use it **instead of** `release.yml`, as `.github/workflows/release.yml`. See [Rust crates](#rust-crates). |
| [`tegami-pr.yml`](tegami-pr.yml) | PR | Builds a release-preview artifact. Runs untrusted PR code but stays read-only. |
| [`tegami-pr-comment.yml`](tegami-pr-comment.yml) | `workflow_run` of the above | Posts the preview as a PR comment with write perms, without running PR code. |
| [`tegami.mts`](tegami.mts) | — | The Tegami config itself. Goes to `scripts/tegami.mts`; fill in `<owner>/<repo>` and `<primary-package>`. |

## Notes

- **Release tooling is Tegami**, the successor to Changesets. Config lives in [`scripts/tegami.mts`](tegami.mts) (all packages share one version via `groups: { all: { syncBump: true } }`, `npm.client: 'bun'`, `github()` plugin). If you prefer Changesets, `/migrate-from-changesets` goes the other way — but the house default is Tegami.
- **Version-PR titles carry the version.** Tegami's default title is a flat "Version Packages"; the `versionPr.create()` hook in `tegami.mts` makes it `chore: release v<version>`, so the merge commit on `main` says which release it was. `create` runs after the draft is applied, so read the bumped version off `this.graph` — don't call `bumpVersion()` there or you bump twice.
- Repos that ship an **app rather than npm packages** (every workspace package `private: true`) also want `github({ release: false })`, and let a tag-triggered `release.yml` own the git tag and artifacts — Tegami's npm provider refuses to tag/release a private package.
- **npm trusted publishing**: trust this repo's `release.yml` with `npm trust github <package> --file release.yml --repo <owner>/<repo> --allow-publish --allow-stage-publish` (details in [`github/settings.md`](../github/settings.md#actions--publishing)). The `id-token: write` permission is what enables OIDC; no secret token is stored.
- **Actions must be allowed to create pull requests**, or `release.yml` can't open the version PR. It's a repo setting, not a workflow one: set it with `gh` as [`github/settings.md`](../github/settings.md#actions--publishing) shows.
- The **PR-preview split** (`tegami-pr.yml` + `tegami-pr-comment.yml`) is deliberate: the workflow that runs untrusted PR code has read-only perms; the one with write perms never runs PR code. Keep them paired.
- For sites, add a `deploy-docs.yml` that builds the Astro docs and deploys to GitHub Pages (`actions/deploy-pages`, `concurrency.group: pages`).

## Rust crates

A repo that publishes crates to crates.io beside its npm packages releases them with the same Tegami run: `cargo()` from `tegami/plugins/cargo` in [`tegami.mts`](tegami.mts) (commented out there), and [`release-cargo.yml`](release-cargo.yml) as `.github/workflows/release.yml`. With the `all` group's `syncBump`, the npm packages and the crates share one version. A changelog entry names a package by name, and a name an npm package and a crate share covers both. In code, a package's id is `npm:<name>` or `cargo:<name>`.

Tegami 1.5's cargo plugin needs the manifests laid out a certain way. Two of these rules work around its bugs:

- **One Cargo workspace, at the repo root.** The plugin reads only `<repo>/Cargo.toml` and its `members`; a workspace in a subfolder (`crates/Cargo.toml`) or a second one beside it is invisible to it. A member that wants profiles of its own (a wasm crate's `opt-level = "s"`) loses them to the root's, so put them there.
- **Each crate states its own `version`, never `version.workspace = true`.** The plugin bumps an inherited `[workspace.package] version` once per crate that inherits it: four crates took 0.0.0 to 0.4.0.
- **A sibling crate is named in each member's own manifest as `{ path = "../x", version = "0.1.0" }`, never in `[workspace.dependencies]`.** The plugin writes a `[workspace.dependencies]` range into a top-level `[dependencies]` table, which a virtual manifest refuses, so the version run fails. In a member's own `[dependencies]` it rewrites the `version` in place. crates.io needs the `version`; a checkout uses the `path`.
- **A crate that builds for one target only** (a wasm32 page module) gets `<crate>/.cargo/config.toml` with `[build] target = "wasm32-unknown-unknown"`. Tegami runs `cargo publish` in the crate's folder, and the publish verify build is otherwise native. Add `[package.metadata.docs.rs] targets = ["wasm32-unknown-unknown"]` so docs.rs builds it too.
- **Every published crate needs `description` and `license`**. Set `repository` and `homepage` once in `[workspace.package]` and inherit them; inheriting those is fine. Drop `publish = false` from every crate that ships.
- **Files a crate reads at build time live inside its folder.** `cargo package` packs only the crate's folder, so an `include_bytes!("../../../fonts/x.woff2")` breaks the published crate. Move the file into the crate; an npm package that ships the same file can point into `crates/<name>/`.
- **Ignore private workspace apps** (examples, demos) with `ignore: [/^<name>-example-/]`, so they stay out of the group.

Before the first push, check both halves locally:

```bash
cargo publish --workspace --dry-run --allow-dirty   # packs and verify-builds every crate
```

Then run `bun run tegami version` in a throwaway clone and read `git diff`: every version should be exactly the next one, with no new tables.

### First release

crates.io trusted publishing is set up per crate, and a crate has to exist before it can be. So the first version of each crate is published by hand, by the user. Merge order:

1. Push. `release.yml` opens the Version Packages PR. That run asks for no crates.io token.
2. From the PR's head commit, the user publishes the crates with their own `cargo login`. Run `cargo publish --workspace` (add `--exclude <crate>` for a single-target crate, then `cargo publish` inside its folder). This is permanent, and an agent's sandbox may refuse it.
3. The user sets up a trusted publisher for each crate on crates.io: Settings → Trusted Publishing → GitHub, `<owner>/<repo>`, workflow `release.yml`. crates.io also takes it over its API, `POST /api/v1/trusted_publishing/github_configs` with `{"github_config":{"crate","repository_owner","repository_name","workflow_filename","environment":null}}` and the user's token in `Authorization` (one call per crate; a token without the `trusted-publishing` scope may be refused). They also run `npm trust` for each npm package ([`github/settings.md`](../github/settings.md#actions--publishing)).
4. Merge the PR. The publish run gets a crates.io token, finds the crates already at that version and skips them, and publishes npm.

Every later release is just merging the Version Packages PR.

### After a publish

- **A new npm version is not installable for a few minutes.** The registry holds it first: it answers 404, and a second publish of that version fails with `409 Cannot publish over previously staged version`. Wait and look again; never re-run the release job to retry it.
- **Install the release into a consumer before calling it done.** A package that ships TypeScript sources can pass its own checks and still break an app. A `.mjs` that a source imports needs a `.d.mts` beside it, because the repo's `allowJs` doesn't reach `node_modules`. Anything Node loads itself, like a Vite plugin from a config, must be JavaScript, because Node strips no types under `node_modules`. A test over `package.json`'s `files` and `exports` keeps both true.

