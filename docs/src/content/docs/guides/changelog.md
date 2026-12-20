---
title: Changelog
description: What changed between versions, and how to move an app along.
---

## 2.0.0

The engine is split into six groups, so an app links only the renderers it uses. An app with a few buttons no longer carries the globe, the charts and the backgrounds in its binary.

- The one `DitherEngine` global is now six: `DitherEngine` (core), `DitherTextEngine`, `DitherChartEngine`, `DitherBackdropEngine`, `DitherWorldEngine` and `DitherMediaEngine`.
- `install!` takes the groups to install: `install!(app, core, text)`. Without groups, `install!(app)` installs all six, as before.
- `format-compact`, `format-decimals` and `format-number` moved from `DitherEngine` to `DitherChartEngine`.

### Moving from 1.x

This release is breaking: `install!(app)` now needs all six globals exported, so an app that exports only `DitherEngine` fails to build with `cannot find type 'DitherTextEngine'`. Pick one of two fixes.

Install only the groups you use, and export their globals. For an app with buttons and dissolving text:

```slint
export { DitherEngine, DitherTextEngine } from "@dither/lib.slint";
```

```rust
dither_slint::install!(app, core, text);
```

Or keep `install!(app)` and export all six:

```slint
export {
    DitherEngine,
    DitherTextEngine,
    DitherChartEngine,
    DitherBackdropEngine,
    DitherWorldEngine,
    DitherMediaEngine,
} from "@dither/lib.slint";
```

If you call a formatting callback yourself, change `DitherEngine.format-number(…)` to `DitherChartEngine.format-number(…)`, and the same for `format-compact` and `format-decimals`. [Install only what you use](../installation/#install-only-what-you-use) lists which group each component needs.
