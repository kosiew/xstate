# Agent Guide for the XState Monorepo

## What this repo contains

- **Pnpm-based monorepo** with workspaces under `packages/*`, `scripts/*`, and legacy docs in `docs/`.
- **Core runtime in `packages/core`** implements the actor model/statecharts; other packages are thin adapters:
  - Framework bindings (`packages/xstate-react`, `xstate-svelte`, `xstate-vue`, `xstate-solid`).
  - Tooling and helpers (`packages/xstate-inspect`, `xstate-immer`, `xstate-store`).
- **Examples** live in `/examples` and are self-contained; templates in `/templates` mirror starter setups.

## Day-to-day workflows

- Install with `pnpm i`. The root `preinstall` ensures pnpm is present; `postinstall` runs `manypkg check` and `preconstruct dev` so local packages resolve to source.
- Run fast feedback commands from the repo root:
  - `pnpm test` (all projects) or `pnpm test:core` for the core package only.
  - `pnpm typecheck` and `pnpm lint` before submitting changes.
  - `pnpm build` runs `preconstruct build`. After building, run `pnpm postinstall` to restore the development redirects that point imports to source files.
- Releases use **Changesets**. When you change public packages, add a changeset with `pnpm changeset` so the automated release PR can pick it up.

## Conventions and notes

- This repository assumes the **built artifacts are ephemeral**; work against TypeScript source and let `preconstruct dev` wire intra-package imports.
- Legacy documentation at `/docs` is built with VuePress and deployed from the `gh-pages` branch; the current docs live elsewhere.
- Husky/lint-staged will format touched `ts/js/json/md` files with Prettier on commit.
