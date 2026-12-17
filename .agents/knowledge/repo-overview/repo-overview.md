---
context: auto
createdAt: 1796034869
id: repo-overview
kind: note
summary: How the react wrapper repository is organised, its component layering, and its build pipeline.
tags: overview, react, p5, library, demo
title: Repo overview - @p5-wrapper/react
updatedAt: 1797508800
---

# Repo overview - @p5-wrapper/react

## What this is

A `React` wrapper component (`P5Canvas`) for integrating `p5.js` sketches into
`React` applications, published to `npm` as `@p5-wrapper/react` and consumed by
downstream projects including the sibling `@p5-wrapper/next` package. The
repository is a library plus a demo in one repo. The `npm` library builds from
`src/` while the GitHub Pages demo builds from `demo/`. Both share one `Vite`
config that switches on mode.

Sketches run in `p5` instance mode (not global mode). The wrapper owns the `p5`
lifecycle. Instances are created when a sketch is provided, destroyed and
recreated when the `sketch` prop changes, and removed on unmount. The `React`
minimum declared in `package.json` is required.

## Layout

- `src/main.tsx` - public API barrel, the library entry point
- `src/components/` - `P5Canvas.tsx`, `P5CanvasGuard.tsx`,
  `P5CanvasWithSketch.tsx`
- `src/contracts/` - `React`-specific contracts, one per file (currently just
  `P5CanvasProps.ts`, which binds common's `OutputNode` to `ReactNode`)
- `tests/` - `Vitest` tests mirroring `src/`, plus `setup.ts` bootstrap
- `config/vite/` - mode switch (`vite.config.ts`), shared path aliases
  (`common.ts`), library build (`library.ts`), demo build (`demo.ts`)
- `demo/` - GitHub Pages demo app in plain JSX (no build type checking) with
  example sketches in `demo/sketches/`
- `dist/` - build output, gitignored

## Component layering

```
P5Canvas        React.memo + propsAreEqual (deep comparison from @p5-wrapper/common)
└─ P5CanvasGuard (lazy)   sketch validation -> fallback, ErrorBoundary (lazy) + Suspense
   └─ P5CanvasWithSketch  refs and effects owning the p5 instance lifecycle
```

The layers exist so that memoisation, validation/error/loading handling, and the
imperative `p5` bridge each stay in one place. `P5CanvasWithSketch` is the only
component that touches the `p5` instance, via the lifecycle utilities
(`updateP5CanvasInstance`, `removeP5CanvasInstance`) from `@p5-wrapper/common`.

## Public API

Everything exported from `src/main.tsx` is public API and semver-protected. The
`P5Canvas` component, the `CanvasContainerClassName` constant
(`"canvas-container"`), and the types `P5CanvasInstance`, `P5CanvasProps`,
`Sketch`, `SketchProps`, and `Updater`. Generic defaults flow through
`SketchProps`. The chain is `Sketch<Props>` -> `P5CanvasInstance<Props>` ->
`Updater<Props>` -> `P5CanvasProps<Props, ReactNode>`.

## Build pipeline

`pnpm build` cleans `dist`, runs `tsc` (type check), builds the library
(`dist/component`, ESM + CJS via `Vite` library mode, types bundled by
`vite-plugin-dts` with `bundleTypes`), then builds the demo (`dist/demo`). The
`exports` map in `package.json` points `types` at `main.d.ts`, `import` at ESM,
and `require` at CJS. The `files` field ships only `README.md` and
`dist/component/*`.

## Commands

- `pnpm format` - `Biome` check with write
- `pnpm lint` - `Biome` check (formatting plus lint), the gate
- `pnpm test`, `pnpm test:coverage`, `pnpm test:watch` - `Vitest`
- `pnpm build:component` - type check plus library build
- `pnpm build:demo` - demo build only
- `pnpm build` - clean and build component plus demo
- `pnpm integrate` - lint, test, build in one command (the CI mirror)

## CI/CD

CI (`continuous-integration.yml`) runs on all pull requests to `main` and on
manual dispatch. It lints, tests with coverage (delta commented on the PR),
builds, and runs an `npm` dry run. CI cancels in-progress runs. CD
(`continuous-deployment.yml`) runs on pushes to `main` and manual dispatch. The
demo deploys to GitHub Pages and the package publishes to `npm` with provenance
plus a GitHub release. CD concurrency never cancels in-progress runs.
`CODEQL.yml` runs security analysis on PRs and pushes to `main`. `pullfrog.yml`
runs on manual dispatch only and hands a prompt to the `Pullfrog` agent via
OIDC. `Dependabot` runs monthly for `npm` and GitHub Actions, one grouped pull
request each, ignoring semver-major updates.
