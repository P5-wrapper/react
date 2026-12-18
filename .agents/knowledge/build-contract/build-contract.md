---
context: search-only
createdAt: 1796034869
id: build-contract
kind: note
summary: The semver-protected build outputs, pinned entry filenames, externals, and the library plus demo build pipeline.
tags: build, vite, exports, npm, pipeline
title: Build contract and pipeline
updatedAt: 1797508800
---

# Build contract and pipeline - @p5-wrapper/react

## Build pipeline

- `pnpm build` cleans `dist`, runs `tsc` (type check), builds the library
  (`dist/component`, ESM + CJS via `Vite` library mode, types bundled by
  `vite-plugin-dts` with `bundleTypes`), then builds the demo (`dist/demo`)
- `package.json` `exports` maps `types` → `main.d.ts`, `import` → ESM, `require`
  → CJS. The `files` field only ships `README.md` and `dist/component/*`

## Pinned entry filenames

The library entry filenames are pinned in `config/vite/library.ts` (`main.mjs` /
`main.cjs`) to match the `package.json` `exports` map. The `.mjs`/`.cjs`
extensions self-describe the module format, which is required because
`"type": "module"` would otherwise treat a `.js` CJS entry as ESM and break
`require()` for Node CJS consumers. This broke a published 5.x release of this
package. `Vite`'s `[format]` placeholder also changed from `esm` to `es` in
`Vite` 8, so the names must never come from the placeholder again. If you change
one side, change both in the same commit.

## Externals

The library externals are `react`, `react/jsx-runtime`, `react-dom`, `p5`, and
`@p5-wrapper/common`. Keep `Rollup` externals, `TypeScript` expectations, and
peer/runtime dependencies in agreement.

## Semver protection

Everything exported from `src/main.tsx` is public API and semver-protected:

- `P5Canvas` - the component
- `CanvasContainerClassName` - CSS class of the container div
  (`"canvas-container"`)
- Types: `P5CanvasInstance`, `P5CanvasProps`, `Sketch`, `SketchProps`, `Updater`

Do not rename, remove, or change the signature of anything exported from
`src/main.tsx` without an explicit versioning discussion. Exports are a semver
contract.
