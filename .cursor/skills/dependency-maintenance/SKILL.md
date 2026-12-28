---
name: dependency-maintenance
description: Run this repo's recurring maintenance — Dependabot alerts, same-major npm upgrades, and Nx migrate — and open a PR. Use when the user asks to check Dependabot, upgrade dependencies, run nx migrate, do maintenance, or when a scheduled agent should keep the toolchain current.
---

# Dependency maintenance

Read `.cursor/rules/dependency-maintenance.mdc` first. Work from an up-to-date `main`. Use `gh`, not GitKraken.

## When this runs

- User: "check dependabot", "dependency upgrade", "nx migrate", "maintenance", "merged, next".
- Scheduled / cloud agent: same pass, then open a PR. Never merge. Never touch release-please.

If Dependabot is empty, `npm outdated` has no `Wanted` bumps, and Nx migrate is skipped, stop. Do not open an empty PR.

## Order

Do all three in one `chore(deps):` PR unless Nx migrate is a large, separate change (then two PRs). Do not mix with release-please.

### 1. Dependabot alerts

```bash
gh api 'repos/thompsonsj/slate-serializers/dependabot/alerts?state=open&per_page=50'
npm ls <pkg> --all
```

For each open alert:

1. Find the parent. Prefer a same-major parent upgrade, `npm update <pkg>` when the declared range already includes the patch, or drop an unused optional peer from the lockfile (do not `npm uninstall` a peer that is not a direct dep; strip the installed package from the lockfile and `npm install` so it is not re-added).
2. If that cannot work and Dependabot already opened a security PR, merge it (or take the same version in this PR and close theirs as superseded).
3. Override only for an exact parent pin (`"minimatch": "11.0.8"`) when a patched version exists, tests pass, and there is no Dependabot PR. Keep overrides scoped to that parent. Do not blanket-override `minimatch` (ESLint still uses 3.x).
4. Otherwise dismiss with a reason (`tolerable_risk`, `not_used`, or `inaccurate`). GitHub requires `state` and `dismissed_reason`. Dismiss after the fix PR merges when the remaining copy is toolchain-only:

```bash
gh api --method PATCH repos/thompsonsj/slate-serializers/dependabot/alerts/<n> \
  -f state=dismissed \
  -f dismissed_reason=tolerable_risk \
  -f dismissed_comment='<why this copy is leftover / not reachable>'
```

Known leftover: glob 8.1.0 under `@nx/rollup` → `@rollup/plugin-commonjs@25` (`glob@^8.0.3`). Patched line is 14.0.6. Dismiss, do not override to glob 14.

### 2. Same-major upgrades

```bash
npm outdated
```

Bump every `Wanted` in `package.json`, then `npm install`. Also `npm update` patched transitives whose parent range already allows them (`css-what`, `postcss-selector-parser`, `cross-spawn`).

Skip majors unless asked: ESLint 10, TypeScript 7, Rollup 5, Slate 0.147+, Babel 8, `@testing-library/jest-dom` 8, `@types/node` 26, `eslint-plugin-react-hooks` 7, `globals` 17, Nx 25.

Do not run `npm audit fix --force`.

### 3. Nx migrate

```bash
npm view nx version
```

Inspect that release's migrations **before** generating them. Pack `nx` **and** every installed `@nx/*` plugin at the target version (especially `@nx/eslint`) and read each `package/migrations.json`, plus nx docs. The ESLint 10 rewrite lives in `@nx/eslint` (`24.1.0-package-updates`), not in `nx` itself.

Skip **without** running `npx nx migrate` when any of these is true:

- It is an Nx **major** and nobody asked for it.
- It rewrites `eslint` to `^10.0.0` (`24.1.0-package-updates` still does this). Stay on ESLint 9 until asked. `eslint-plugin-import`, `eslint-plugin-jsx-a11y`, and `eslint-plugin-react` have no v10 release.
- It does not move Nx's exact `minimatch` 11.0.8 / `smol-toml` 1.9.0 pins or `@rollup/plugin-commonjs@25` glob 8, and there is no other reason to take it.

If you skip, say so on the PR. Keep scoped overrides for Nx exact pins (`smol-toml` 1.9.1, `minimatch` 11.0.10, `semver` 7.8.6) until Nx ships those versions itself.

Only run `npx nx migrate <same-major>` when you are taking it. Snapshot `package.json` and `migrations.json` first (copy them aside). Then inspect the generated files before `npx nx migrate --run-migrations`. After generators finish, delete `migrations.json` only if they left a completed file you no longer need, then build/test/lint.

If you already ran `npx nx migrate` and then skip: restore the snapshots. That reverts every migrate edit (`nx` / `@nx/*`, `eslint` `^10.0.0`, `@eslint/js`, `typescript-eslint`, and anything else generate wrote) and keeps the step-2 same-major bumps. Then `npm install`. Do not `git checkout package.json`; that would drop step 2. If you have no snapshot, restore those keys by hand from the post-step-2 `package.json` / this repo's existing `migrations.json`.

## Validate

```bash
npm run build
npm test
npx nx run-many --all --target=lint
```

`chore:` / `docs:` do not release. `fix:` in a linked package does.

## After merge

Confirm alerts auto-closed. Dismiss what remains. Close leftover Dependabot PRs that conflict with `main` (`gh pr close`, comment that this repo already took the version).

## Scheduled agent

Open a PR from `chore/deps-maintenance-YYYY-MM-DD`. Title like `chore(deps): same-major batch and toolchain advisories`. Never merge, never `--force`, never edit a release-please branch. If Nx migrate is skipped, one sentence on the PR is enough.
