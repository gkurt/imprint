# IMPRINT.md

> **AI agents: this is the manifest.** It describes how Gokhan (`gkurt`) sets up a
> repository and where each preference lives. To "imprint" a repo means: apply
> these preferences to it, adapting to the project's language and archetype.

If you were invoked via the `imprint` skill, you already resolved this file from
an imprint source — a local directory or a `<username>/imprint` repo (public or
private). Read the paths below relative to that source, not the repo you're
imprinting. Follow the procedure below.

## How to imprint a repository

Work top to bottom. **Adapt, don't clobber**: detect what the target repo already
is (language, existing configs, monorepo or not), copy the relevant templates,
and merge rather than blindly overwrite. If a file already exists and differs
meaningfully, show the diff and ask before replacing.

1. **Read [`stack/README.md`](stack/README.md) first.** It's the philosophy — the
   runtime, language, and library defaults everything else assumes (Bun +
   TypeScript + `bun lint`/`bun fmt`/`bun check` + ESM). Decide the project archetype before copying files.

2. **Config files** — [`config/`](config/). Copy into the repo root:
   | Source | Destination |
   | --- | --- |
   | [`config/tsconfig.json`](config/tsconfig.json) | `tsconfig.json` |
   | [`config/lint-plugin.js`](config/lint-plugin.js) | `scripts/lint-plugin.js` (local rules `[lint]` in `bunfig.toml` loads) |
   | [`config/bunfig.toml`](config/bunfig.toml) | `bunfig.toml` (includes the `[lint]` linter and `[fmt]` formatter config) |
   | [`config/editorconfig`](config/editorconfig) | `.editorconfig` |
   | [`config/gitignore`](config/gitignore) | `.gitignore` |
   | [`config/gitattributes`](config/gitattributes) | `.gitattributes` (LF line endings; in an existing repo, then run `git add --renormalize .` and commit what it changes) |
   | [`config/package.template.json`](config/package.template.json) | `package.json` (fill placeholders; merge into an existing one) |
   | [`config/tsconfig.project.json`](config/tsconfig.project.json) | `packages/<pkg>/tsconfig.json` in monorepos |
   | [`config/pre-commit`](config/pre-commit) | `.githooks/pre-commit` (executable: `git add --chmod=+x`; `prepare` points `core.hooksPath` at it; it runs the `staged` script) |

   Then install the tooling at its latest version (the template carries no versions):

   ```bash
   bun add -d @types/bun typescript
   ```

   Linting, formatting and type checking need no packages: `bun lint`, `bun fmt` and
   `bun check` are built into Bun 1.5+ (`bun upgrade` if `bun --version` is older).
   Replace what the repo already has:

   - **Oxlint or ESLint**: run `bun lint --doctor --no-script` before copying
     `bunfig.toml` to see what runs natively. Move the project's own rules into `[lint]`,
     delete the old config (`bun lint` fails when it finds one beside our `[lint]`), and
     remove the packages (`oxlint`, `oxlint-tsgolint`, …). `eslint-disable` and
     `oxlint-disable` comments keep working.
   - **Prettier or Oxfmt**: run `bun fmt --doctor`, move the settings into `[fmt]`,
     delete the old config, and remove the packages it lists.
   - **husky and lint-staged**: use the hook above. Delete `.husky/` and the
     `lint-staged` key, `bun remove husky lint-staged`, and run `bun i` so `prepare`
     moves `core.hooksPath` off `.husky/_`.
   - **An earlier imprint**: also delete `scripts/oxlint-plugin.js` and
     `scripts/staged.ts`.

   The dotless names (`editorconfig`, `gitignore`, `gitattributes`) are stored
   that way so they don't take effect inside this repo — **rename on copy**.

3. **IDE settings** — [`ide/`](ide/). Copy `extensions.json` and `settings.json`
   into `.vscode/`. See [`ide/README.md`](ide/README.md) for per-language add-ons.

4. **Agent instructions** — [`agents/`](agents/). Copy
   [`AGENTS.base.md`](agents/AGENTS.base.md) → `AGENTS.md` and fill in the
   project-specific sections; copy [`CLAUDE.md`](agents/CLAUDE.md) verbatim.

5. **CI & release** — [`ci/`](ci/). Copy the workflows into `.github/workflows/`.
   See [`ci/README.md`](ci/README.md). Use `ci.yml` always; add the Tegami
   `release.yml` + PR-preview pair for publishable packages, plus
   [`ci/tegami.mts`](ci/tegami.mts) → `scripts/tegami.mts` (fill in the repo slug
   and the primary package name). A repo that also publishes Rust crates uses
   [`ci/release-cargo.yml`](ci/release-cargo.yml) as its `release.yml` and the
   `cargo()` plugin, and lays out its manifests per
   [`ci/README.md` § Rust crates](ci/README.md#rust-crates).

6. **Agent skills** — [`skills/`](skills/). Install every skill there except `imprint`
   that fits the project into `.claude/skills/<name>/`. Each skill's entry in
   [`skills/README.md`](skills/README.md) and its `SKILL.md` description say when it
   applies (e.g. `changelog` only with the Tegami release setup from step 5). If the
   repo already has the skill, update it rather than adding a second copy.

7. **GitHub repo settings** — [`github/settings.md`](github/settings.md). Apply
   merge settings and publishing config (ideally with `gh`).
   With the Tegami release workflow, always allow GitHub Actions to create pull
   requests ([Actions & publishing](github/settings.md#actions--publishing)) —
   set it with `gh` and confirm it, don't leave it to the user.

8. **Finish**: install deps (`bun i`), run `bun run checks`, and fix anything the
   linter/formatter flags. Report what you changed, which skills you installed or
   skipped, and what still needs the user's hand (the `npm trust` command from
   [`github/settings.md`](github/settings.md#actions--publishing), filled in for each
   published package; for crates, their first publish and each crate's crates.io
   trusted publisher; an Actions permission the organization blocks).

## Directory map

| Folder | Contains |
| --- | --- |
| [`stack/`](stack/) | Runtime/language/library preferences + per-archetype setup notes. **Read first.** |
| [`config/`](config/) | Drop-in config files: tsconfig, bunfig (+ `bun lint` and `bun fmt` config), local lint rules plugin, editorconfig, gitignore, gitattributes, package.json template, pre-commit hook. |
| [`ide/`](ide/) | `.vscode` extensions + settings. |
| [`agents/`](agents/) | `AGENTS.md` base and `CLAUDE.md` pointer. |
| [`ci/`](ci/) | GitHub Actions: CI + Tegami release/PR-preview workflows, and the `scripts/tegami.mts` config. |
| [`github/`](github/) | GitHub repo settings checklist. |
| [`skills/`](skills/) | Agent skills: [`imprint`](skills/imprint/), which drives this, and the skills step 6 installs into projects. |

## Principles behind the choices

- **One toolchain per job**: Bun for everything — runtime, package manager, tests, linting (`bun lint`, not ESLint or Oxlint), formatting (`bun fmt`, not Prettier) and type checking (`bun check`, not `tsc`).
- **Run source in dev, ship built code**: the `<pkg>@dev` export condition.
- **Modern but strict**: TypeScript 7.1, ESM-only, `strict` + `noUncheckedIndexedAccess`.
- **`AGENTS.md` is canonical**; every other assistant file points at it. It holds only what every task needs — mechanical rules go in lint/format/tsconfig, task-specific ones in skills.
- **Consistency across repos**: same script names, same formatter values, same CI shape.
