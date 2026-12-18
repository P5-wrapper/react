---
context: search-only
createdAt: 1796034869
id: architecture
kind: note
summary: The deliberately layered component tree, the generic contract chain, and the rules that protect them.
tags: architecture, components, contracts, react, p5
title: Component layering and code philosophy
updatedAt: 1797508800
---

# Component layering and code philosophy - @p5-wrapper/react

## Layering

```
P5Canvas (src/components/P5Canvas.tsx)
  React.memo + propsAreEqual (from @p5-wrapper/common, microdiff deep comparison)
  └─ P5CanvasGuard (lazy)
       sketch validation → fallback UI or
       ErrorBoundary (lazy react-error-boundary) + Suspense
       └─ P5CanvasWithSketch
            refs: canvasContainerRef, p5CanvasInstanceRef, updaterRef
            effects: create/update instance on sketch change,
                     updateWithProps + updater on props change,
                     remove instance on unmount
            renders: div.canvas-container with children
```

Why the layers exist:

- `P5Canvas` only handles memoisation, a deep comparison (common's
  `propsAreEqual`, powered by `microdiff`) so `p5` is not needlessly recreated
- `P5CanvasGuard` handles absence (missing `sketch` → `fallback`), errors
  (`error` render prop → error boundary), and async loading (`loading` →
  suspense)
- `P5CanvasWithSketch` is the only place that touches the `p5` instance
  lifecycle via common's utilities

Responsibilities stay in their layer. Utils never import components, and
contracts never import utils.

## Generic contract chain

Shared `p5` contracts (`Sketch`, `P5CanvasInstance`, `Updater`, `SketchProps`,
refs, and the generic `P5CanvasProps<Props, OutputNode>`) come from
`@p5-wrapper/common`. The only local contract is
`src/contracts/P5CanvasProps.ts`, which binds common's `OutputNode` to
`ReactNode`. Understand the generic chain (`Sketch<Props>` →
`P5CanvasInstance<Props>` → `Updater<Props>` →
`P5CanvasProps<Props, ReactNode>`) before touching any of them.

## Code philosophy

- Functional and declarative. Components are function components. Utilities are
  pure functions that take arguments and return values and never reach for
  globals or hidden state
- One contract per file, one export per file. `React`-specific contracts live in
  `src/contracts/`, one file per contract, named after the export. Anything
  shared across frameworks belongs in `@p5-wrapper/common`, not here
- Imperative `p5`, declarative `React`. `p5` instances are imperative and
  mutable by nature. The bridge is contained entirely in `P5CanvasWithSketch`.
  Do not leak imperative `p5` patterns into the `React` layer above
- Lazy boundaries. `P5CanvasGuard` and `react-error-boundary` are lazily
  imported so consumers who never trigger them never pay the bundle cost. Any
  new heavy dependency must follow the same `React.lazy` pattern
