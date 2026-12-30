# Svelte Meta Tags Coding Agent Guide

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

This is a **pnpm workspace monorepo** driven through the Vite+ `vp` CLI (`vp install`, `vp run`, `vp exec`); `vp` resolves the pnpm version pinned via `packageManager` in the root `package.json` and runs it under the hood. The Node version is pinned via `devEngines.runtime` in the root `package.json` — check that file for the current values. All shared dependency versions live in the `catalog:` block of `pnpm-workspace.yaml`; package `package.json` files reference them via `"catalog:"` and should not pin versions directly.

Workspace members:

- `packages/svelte-meta-tags/` — the published library (the only public package). Source is in `src/lib/`. The package consumes itself via the SvelteKit dev app under `src/routes/` for local iteration.
- `tests/svelte-5/` — a SvelteKit app dedicated to **Playwright e2e tests**. Each route under `src/routes/<feature>/` corresponds to a `tests/<feature>.test.ts` that asserts the rendered `<head>` markup. This is where new feature behavior must be verified (per `CONTRIBUTING.md`).
- `example/` — a runnable SvelteKit demo of the library. It has no tests of its own, but CI's `test` job builds it (`vp run --filter example build`) as a smoke check.
- `docs/` — Blume (a markdown-first docs framework on Astro) documentation site (deployed to GitHub Pages by `.github/workflows/deploy-docs.yml` only when `docs/**` changes). It is **bilingual**: English pages live in `docs/content/`, Japanese translations in `docs/content/ja/` (mirrored paths). Site config (i18n, redirects, deployment base) lives in `docs/blume.config.ts`; section ordering comes from `meta.$.ts` files in the English content directories plus each page's `sidebar.order` frontmatter. When documenting a feature, update **both** locales.

Non-workspace directories worth knowing: `.agents/skills/` holds vendored Svelte AI skills (`svelte-code-writer`, `svelte-core-bestpractices`) pulled from `sveltejs/ai-tools` and pinned by hash in `skills-lock.json`; `.claude/skills/` symlinks into it. Do **not** hand-edit these files — they are managed by their lock file. Do follow their guidance when writing Svelte code.

## Common commands

Run from repo root unless noted. Root `dev` / `build` / `preview` / `package` / `check` / `test` fan out to every workspace via `vp run -r` (dependency order; `dev` and `preview` use `--parallel` because they never exit).

```bash
vp install                 # install workspace deps (pnpm under the hood, uses pnpm catalog)
vp run dev                 # run dev servers across workspaces
vp run build               # build all workspaces
vp run package             # svelte-kit sync && svelte-package && publint (library output -> packages/svelte-meta-tags/dist)
vp run check               # svelte-check across workspaces
vp run lint                # vp check (Oxfmt + Oxlint) && eslint . && node scripts/validate-skills.mjs (SKILL.md frontmatter)
vp run format              # vp fmt .
vp run test                # runs every workspace's `test` (vitest in lib, playwright in tests/svelte-5)
```

Per-workspace commands (use these to scope work):

```bash
# Unit tests for deepMerge / define helpers and JsonLd schema types
vp run --filter svelte-meta-tags test
cd packages/svelte-meta-tags && vp test tests/deepMerge/deepMerge.test.ts         # single file

# Playwright e2e (chromium / firefox / webkit). vp build && vp preview is started by playwright.config.ts.
vp run --filter svelte-5 test
cd tests/svelte-5 && vp exec playwright test tests/twitter.test.ts                 # single file
cd tests/svelte-5 && vp exec playwright test --project=chromium                    # one browser
```

**`tests/svelte-5` imports `svelte-meta-tags` as `workspace:*` and resolves it from `dist/`.** Run `vp run package` (or `vp run --filter svelte-meta-tags package`) first whenever you change library source — CI does this before building the example app and running `vp run test`. Without it, e2e tests will run against stale published artifacts.

## Library architecture

The public surface is intentionally small (`packages/svelte-meta-tags/src/lib/index.ts`):

- **`<MetaTags>`** — single Svelte 5 component (`MetaTags.svelte`) that renders **all** SEO/meta/link/Twitter/OpenGraph/Facebook tags into `<svelte:head>`. It uses runes (`$props`, `$derived`, `$effect`) and accepts `Partial<MetaTagsProps>`. Adding a new meta surface means: extend `types.d.ts`, render the conditional block in `MetaTags.svelte`, add a route under `tests/svelte-5/src/routes/<feature>/` and a corresponding `tests/<feature>.test.ts`, document it under `docs/content/` (en + ja), and add a changeset (see Releases).
- **Agent Skills** (`skills/svelte-meta-tags-setup/`, `skills/svelte-meta-tags-companion/`) — distributed via `npx skills add` (see `docs/content/guides/agent-skills.md`). If the canonical `deepMerge` + `define*` + `<MetaTags>` wiring pattern changes, or a new common usage mistake is identified, update the relevant `SKILL.md` alongside the docs change. `vp run lint` validates each `SKILL.md` frontmatter: `name` must equal the directory name and `description` must be a single non-empty line.
- **`<JsonLd>`** — renders `application/ld+json` either in `<svelte:head>` (`output="head"`, default) or inline (`output="body"`). The `schema` prop accepts `schema-dts` types, plain objects, arrays (multiple JSON-LD blocks), or a `{ '@graph': [...] }` wrapper. `@context: https://schema.org` is auto-injected. The literal `<script>` string is split (`'<scri' + 'pt'`) on purpose to bypass HTML parser confusion — preserve this when editing.
- **`deepMerge(target, source)`** — recursive merge utility used by consumers to combine `baseMetaTags` (layout) with `pageMetaTags` (page). Arrays are **replaced**, not concatenated. `Date` and functions are never merged into — and when the **target** value is a `Date`/function it wins over the source value (the reverse of the usual source-wins rule). A source value of `undefined` keeps the target value.
- **`defineBaseMetaTags` / `definePageMetaTags`** — thin wrappers that `Object.freeze` the input and namespace it under `baseMetaTags` / `pageMetaTags`. They exist solely to type and shape SvelteKit `load` return values; the canonical consumer pattern is:

  ```ts
  // +layout.ts
  export const load = () => ({ ...defineBaseMetaTags({ ... }) });
  // +page.ts
  export const load = () => ({ ...definePageMetaTags({ ... }) });
  // +layout.svelte
  let metaTags = $derived(deepMerge(data.baseMetaTags, page.data.pageMetaTags));
  <MetaTags {...metaTags} />
  ```

  The `example/` and `tests/svelte-5/` apps both follow this pattern.

### Behaviors that are easy to break

- **Twitter fallback chain**: `twitter.title || openGraph.title || updatedTitle` (and the same shape for `description`). The `twitterFallback*` test routes lock this in — preserve the precedence when touching `MetaTags.svelte`.
- **OpenGraph fallbacks**: `og:title` falls back to the (templated) `title`, `og:description` to `description`, and `og:url` to `canonical`. These only render when the `openGraph` prop is present at all.
- **`titleTemplate`**: `%s` placeholder is substituted with `title`; if `title` is missing, the template is **not** applied alone — no `<title>` is rendered.
- **`robots` default**: `'index,follow'` — a `<meta name="robots">` tag is rendered even when the consumer passes nothing.
- **`og:type`-conditional blocks**: `article`, `book`, `profile`, and `video.movie | video.episode | video.tv_show | video.other` each render a distinct sub-block. Adding a new structured type means matching it in the `og:type.toLowerCase()` chain _and_ adding fields to `OpenGraph` in `types.d.ts`.
- **`additionalMetaTags`**: when an entry has `httpEquiv`, it is emitted as `http-equiv` (HTML attribute name). Don't normalize this away.
- **`openGraph.image` vs `openGraph.images`**: `image` (singular) is an alias prepended to `images`; both render as `og:image`. See `openGraphImage.test.ts`.
- **`robots: false`**: suppresses the `<meta name="robots">` tag entirely. Setting `additionalRobotsProps` while `robots` is falsy logs a `console.warn` (covered by `$effect`).

## Releases

Versioning and publishing go through **Changesets**:

1. Add a changeset describing the user-facing change. `vp exec changeset` is an interactive prompt — as an agent, write `.changeset/<short-slug>.md` directly instead. The only published package is `svelte-meta-tags`; bump is `patch` / `minor` / `major`:

   ```md
   ---
   'svelte-meta-tags': minor
   ---

   feat: add `openGraph.image` as a shortcut alias for a single image.
   ```

   Internal-only changes (docs site, tests, CI, example app) need **no** changeset.

2. On merge to `main`, `.github/workflows/release.yml` runs `changesets/action`, which either opens/updates a "Version Packages" PR (bumping `packages/svelte-meta-tags/package.json` + CHANGELOG) or, when that PR is merged, runs `vp run release` (`changeset publish`) to publish to npm with provenance.

Do **not** bump versions or edit `CHANGELOG.md` manually. `pnpm-workspace.yaml` sets a `minimumReleaseAge` for catalog dependency updates so Renovate waits before pulling new releases — preserve that field when editing the workspace file.

## CI and workflows

- `ci.yml` runs three jobs on every PR: `lint` (`vp run lint`), `check` (`vp run package` then `vp run check`), and `test` (`vp run package`, `vp run --filter example build`, `vp run --filter docs build`, then `vp run test` across all three Playwright browsers; Playwright's `webServer` builds `tests/svelte-5` itself). Replicate that order locally before opening a PR.
- The Version Packages pull request is opened by `changesets/action` with `GITHUB_TOKEN`, so GitHub holds its own `ci.yml` run until someone with write access approves it. `release.yml` therefore also starts `ci.yml` on `changeset-release/main` with `workflow_dispatch`, which runs the checks without approval. The held run still keeps the pull request blocked: check that `lint`, `check` and `test` are green, then merge with admin rights, or select **Approve workflows to run** to merge normally.
- All GitHub Actions are **pinned to a commit SHA** with a `# vX.Y.Z` comment (Renovate keeps them updated). Preserve this style when adding or editing workflow steps — never use a bare tag like `@v6`. Local composite actions use the self-repository syntax (`uses: $/.github/workflows/<name>`), not `./`, so they resolve from the workflow's commit rather than the runner workspace.
- Node and pnpm versions are resolved at runtime from the root `package.json` (`devEngines.runtime.version` / `packageManager`) by `vp`, which the composite action `.github/workflows/setup-vp/` installs via `voidzero-dev/setup-vp` (used by `ci.yml`, `release.yml` and `deploy-docs.yml`). To change a toolchain version, edit `package.json` only — not the workflows.

## Tooling notes

- **Vite+** (`vite-plus`, `vp` CLI) provides Vite, Vitest, Oxlint and Oxfmt. `vite` in the catalog is aliased to `@voidzero-dev/vite-plus-core` and forced on every package via `overrides`. Lint and format config live in the `lint` / `fmt` blocks of the root `vite.config.ts`; there is no Prettier config.
- **Oxfmt**: 120 col, single quotes, no trailing commas, formats `*.svelte` natively. Run `vp run format` before committing — CI's `lint` job will fail otherwise.
- **Oxlint**: lints all JS/TS, but only the `<script>` blocks of `.svelte` files. Type-aware linting is off; `svelte-check` (`vp run check`) covers types.
- **ESLint**: runs only on `*.svelte` / `*.svelte.{ts,js}` (`eslint.config.js`) to cover what Oxlint can't see: `eslint-plugin-svelte`'s template rules, plus `@typescript-eslint/no-unused-vars` in `.svelte` (Oxlint skips it there because it can't see template usages). Don't add general JS/TS rules here — those belong in Oxlint. `svelte/no-at-html-tags` is intentionally disabled (required by `JsonLd.svelte`'s `{@html}` injection). `svelte/no-unused-props` runs with `checkImportedTypes: true` (needs `projectService`), so a field added to `MetaTagsProps` / `JsonLdProps` but not destructured in the component fails lint.
- **Svelte 5 only**: use runes (`$props`, `$state`, `$derived`, `$effect`) — do not introduce Svelte 4 reactive `$:` syntax. The supported Svelte range lives in `peerDependencies` of `packages/svelte-meta-tags/package.json`.
- **`schema-dts`** is a runtime dependency (used purely for types in `JsonLd`). Keep it in `dependencies`, not `devDependencies`.
