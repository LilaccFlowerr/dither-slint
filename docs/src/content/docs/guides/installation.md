---
title: Quick start
description: A running dither-slint app in four files.
---

dither-slint is a Slint library with a small Rust engine behind it, so it needs four things: the crate, a `build.rs` that tells the Slint compiler where the library is, one line in your `.slint` file, and one line in `main.rs`. Create a new project with `cargo new my-app` and use these files.

## Cargo.toml

```toml
[dependencies]
dither-slint = "2"
slint = "1.18"

[build-dependencies]
dither-slint = "2"
slint-build = "1.18"

[profile.dev.package."*"]
opt-level = 3
```

The crate is in both lists. Your app uses the engine, and your `build.rs` uses the path to the `.slint` files. The last block turns optimisation on for dependencies: the dots are computed on the CPU, and a debug build without it is slow.

## build.rs

```rust
fn main() {
    let config = slint_build::CompilerConfiguration::new()
        .with_library_paths(dither_slint::library_paths());
    slint_build::compile_with_config("ui/app.slint", config).unwrap();
}
```

`library_paths()` makes `@dither` mean "the dither-slint library" in your `.slint` files.

## ui/app.slint

```slint
import { DitherButton } from "@dither/lib.slint";
export {
    DitherEngine,
    DitherTextEngine,
    DitherChartEngine,
    DitherBackdropEngine,
    DitherWorldEngine,
    DitherMediaEngine,
} from "@dither/lib.slint";

export component AppWindow inherits Window {
    width: 320px;
    height: 160px;

    DitherButton {
        text: "Deploy";
        clicked => {
            debug("deployed");
        }
    }
}
```

You import every name you use, including enums such as `DitherFill`. [Importing](../importing/) explains how, and every component page starts with the line to copy. The `export` block hands the six engine globals to Rust, which is what the next step needs. An app that uses only a few components can export fewer of them: see [Install only what you use](#install-only-what-you-use).

## src/main.rs

```rust
slint::include_modules!();

fn main() -> Result<(), slint::PlatformError> {
    let app = AppWindow::new()?;
    dither_slint::install!(app);
    app.run()
}
```

The dots are drawn in Rust, so `install!` connects the engine to your window. Call it once, right after you create the window and before `run()`. With only the window as argument it connects every part of the engine, so every global in the `export` block above has to be there.

## Run it

```bash
cargo run
```

You should see a button with a band of dots along its top and bottom edge. If the button is flat and has no dots, the engine is not connected: check the `install!` line and the `export` block. [Troubleshooting](../troubleshooting/) lists the other messages you can run into.

## Install only what you use

The engine is split into six groups. `install!(app)` installs all of them, and the renderers of all of them end up in your binary, the globe and the charts too. Name the groups you use instead, and only those are linked:

```rust
dither_slint::install!(app, core, text);
```

Export the global of every group you install, and no others are needed:

```slint
export { DitherEngine, DitherTextEngine } from "@dither/lib.slint";
```

| Group | Global | Components |
| --- | --- | --- |
| `core` | `DitherEngine` | DitherButton, DitherBadge, DitherCard, DitherDivider, DitherGradient, DitherSwitch, DitherSlider, DitherInput, DitherTabs, DitherDropdownMenu, DitherAvatar, DitherAvatarGroup, DitherLoader, DitherSkeleton, DitherEmptyState, DitherProgressBar, DitherFx |
| `text` | `DitherTextEngine` | DitherText, DitherDissolveText, DitherScrambleText |
| `charts` | `DitherChartEngine` | DitherLineChart, DitherAreaChart, DitherBarChart, DitherDonutChart, DitherRadarChart, DitherHeatmap, DitherPixelArea, DitherTreemap, DitherSparkline, DitherStatCard, DitherUptimeBar, DitherGauge, DitherNumber |
| `backdrops` | `DitherBackdropEngine` | DitherShader and the animated backgrounds, except DitherGlobe and DitherDotMap |
| `world` | `DitherWorldEngine` | DitherGlobe, DitherDotMap |
| `media` | `DitherMediaEngine` | DitherImage, DitherImageCompare, DitherScrollReveal, DitherLogo, DitherLogoMarquee |

Some components need `core` as well, because they mix their colours or draw a plain fill through it: every chart except DitherGauge, DitherLogoMarquee, and the backgrounds DitherAurora, DitherContours, DitherHalftone, DitherMeshGradient, DitherRetroGrid, DitherRipples, DitherSilk, DitherStarfield and DitherWaves. When in doubt, add `core`.

The groups decide what `install!` links. `dither_slint::field::register`, for a [field of your own](../../engine/write-your-own/), shares one list with the built-in backgrounds and links them as well, but a field only shows in a `DitherShader`, which needs `backdrops` anyway.

A component whose group is not installed is drawn flat, like a component without `install!` at all. Most still keep their size, but DitherDotMap gets its height from the engine and collapses to nothing. A misspelt group name stops the build:

```text
error: unknown dither_slint::install! group `txt`; expected one of: core, text, charts, backdrops, world, media
```

## Next

[Concepts](../concepts/) explains what cell, matrix, level, fill and bloom mean. [Theming](../theming/) sets the colours and the motion of the whole app in one place.
