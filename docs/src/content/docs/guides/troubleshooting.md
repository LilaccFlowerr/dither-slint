---
title: Troubleshooting
description: What the common errors mean and how to fix them.
---

## The button or card is flat and has no dots

The engine is not connected. The component is drawn, but nothing fills it with dots, and there is no error. Check both halves: the `export` of the engine globals in the `.slint` file of your window, and

```rust
dither_slint::install!(app);
```

in `main.rs`, after you create the window and before `run()`. See [Quick start](../installation/).

If `install!` names its groups, as in `install!(app, core, text)`, check that the group of the flat component is in the list. A chart needs `charts`, a globe `world`, a photo `media`. Most charts and some backgrounds need `core` too. The table in [Install only what you use](../installation/#install-only-what-you-use) lists every component.

## Cannot access id 'DitherSomething'

```text
error: Cannot access id 'DitherScrambleMode'
```

The name is used in your `.slint` file but not imported. Add it to the import line, or copy the line from the component page. Check the spelling too: `DitherScrambleTrigger` is not `DitherScrambeTrigger`. See [Importing](../importing/).

## The Rust build fails at `install!`

```text
error[E0425]: cannot find type `DitherChartEngine` in this scope
    --> src/main.rs:5:5
     |
   5 |     dither_slint::install!(app);
```

Often next to errors about other types, such as `cannot find type 'DitherDonutSpec'`, or warnings such as `use of deprecated type alias 'DitherProgressSpan': ... is not part of the public API`. They all have one cause: `install!` connects a group whose global the `.slint` file of your window does not export. The first error often names a helper type such as `DitherTrendFrame` or `DitherDissolveSpec`; look further down the list for a name ending in `Engine`, which is the missing global. Either export it next to the ones you already export:

```slint
export { DitherEngine, DitherChartEngine } from "@dither/lib.slint";
```

or leave the group out of `install!`. A plain `install!(app)` installs all six groups and needs all six globals:

| Group | Global |
| --- | --- |
| `core` | `DitherEngine` |
| `text` | `DitherTextEngine` |
| `charts` | `DitherChartEngine` |
| `backdrops` | `DitherBackdropEngine` |
| `world` | `DitherWorldEngine` |
| `media` | `DitherMediaEngine` |

An app written for dither-slint 1 exports only `DitherEngine`. See [Changelog](../changelog/) for the move to 2.

## Unknown install! group

```text
error: unknown dither_slint::install! group `txt`; expected one of: core, text, charts, backdrops, world, media
```

A group name in `install!` is misspelt. The message lists the names that exist.

## Cannot find requested import "@dither/lib.slint"

```text
error: Cannot find requested import "@dither/lib.slint" in the library search path
```

Your `build.rs` does not pass the library paths to the compiler. It has to look like this:

```rust
let config = slint_build::CompilerConfiguration::new()
    .with_library_paths(dither_slint::library_paths());
slint_build::compile_with_config("ui/app.slint", config).unwrap();
```

`dither-slint` must also be in `[build-dependencies]`, not only in `[dependencies]`.

## The debug build is slow

The dots are computed on the CPU, and a debug build without optimisation is slow. Turn it on for dependencies only:

```toml
[profile.dev.package."*"]
opt-level = 3
```

## Nothing moves

Motion follows `DitherTheme.animated`. If you set it to `false` somewhere, every component stands still unless it sets `animated: true` itself. See [Theming](../theming/).
