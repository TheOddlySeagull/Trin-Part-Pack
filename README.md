<div align="center">

# Trin Part Pack — Engines, Wheels, Seats, More

Immersive Vehicles (MTS/IV) parts pack providing engines, wheels, seats, crates, decor, and crafting elements used by Trin packs.

</div>

[![Discord](https://img.shields.io/badge/Discord-join-7289DA?logo=discord&logoColor=white)](https://discord.gg/ujQR3wf)
[![Build Status](https://github.com/TheOddlySeagull/Trin-Part-Pack/actions/workflows/build.yml/badge.svg)](https://github.com/TheOddlySeagull/Trin-Part-Pack/actions/workflows/build.yml)

## Overview

The Trin Part Pack supplies the reusable parts required by Trin vehicle and content packs. Many Trin vehicles won’t spawn without this pack installed.

- Required by: Trin Civil Pack, others
- Build targets: 1.12.2, 1.16.5, and 1.20.1.
- Supported Minecraft versions and mod loaders are recorded in the shared
  `utils/release_compatibility.json` mapping in the pinned submodule.
  Use the JAR corresponding to the build target in that mapping.

## Download

- GitHub Actions artifacts: each CI run uploads JARs for 1.12.2, 1.16.5, and 1.20.1.
- Releases: push a version tag (for example, `2.28.1`) to trigger a release with attached JARs. The tag is the release version source of truth.

## Requirements

- Minecraft with Immersive Vehicles (MTS/IV)
- This pack’s JAR in your `mods` folder

## Installation (Players)

1. Install Immersive Vehicles (MTS/IV).
2. Download the Trin Part Pack JAR for your MC version.
3. Place it into your `mods` folder.
4. Launch the game.

## Building (Developers)

Prerequisites:
- JDK 8 for Minecraft 1.12.2 and 1.16.5; JDK 17 for Minecraft 1.20.1.
- Python 3.10+ and Git (Gradle wrapper included).

The build uses [Trin-Pack-Utils](https://github.com/TheOddlySeagull/Trin-Pack-Utils)
as a pinned Git submodule. From the repository root, initialise it after cloning
or pulling changes:

```sh
git submodule update --init --recursive
python -m pip install -r utils/requirements.txt
```

Build all three Minecraft versions using the shared compiler (replace the JDK
paths with your installations):

```sh
python utils/compile.py --java8-home "/path/to/jdk8" --java17-home "/path/to/jdk17"
```

Build only one target, for example Minecraft 1.20.1:

```sh
python utils/compile.py --versions 1.20.1 --java17-home "/path/to/jdk17"
```

The same commands work on Windows with the appropriate JDK paths, e.g.
`C:\Program Files\Eclipse Adoptium\jdk-17`. The compiler uses the
platform's Gradle wrapper. Artifacts appear under `out/`.

The pack's requirements are declared in `pack-utils.json`. ID conversion
runs for every configured target; item models and PNG relocation run only
for 1.20.1. Specular generation and JSON validation are disabled to preserve
the existing build pipeline. The compiler restores source IDs, generated
models and original texture locations after a build, including ordinary
build failures. Do not edit the assets during compilation.

CI:
- GitHub Actions checks out the pinned submodule, builds on push/PR, uploads
  artifacts for all three targets, and publishes releases on version tags.
- Each build also generates release compatibility metadata from the actual
  JAR filenames. GitHub Releases include the compatibility table in the
  release notes and attach `release-compatibility.json` for use when publishing
  the same three JARs to CurseForge and Modrinth. External uploads remain manual.
- Tagged builds embed the tag version in all Forge and NeoForge metadata files.
  Non-tag and local builds use `global_version`, unless
  `--release-version <version>` is supplied to the shared compiler.
- To update the shared tools, select a new commit inside `utils` and commit
  the changed submodule pointer in this repository.

## Wheel effects

The road wheel particle and sound definitions are generated using the shared utility:

```sh
python utils/generate_wheel_effects.py --profile wheel-effects.json "mccore/src/main/resources/assets/iv_tpp/jsondefs/parts/g wheels" "mccore/src/main/resources/assets/iv_tpp/jsondefs/parts/g wheels TXS"
```

Commit the resulting wheel JSONs so they are available in dev mode and in all
builds. Only road wheels are generated; the bicycle keeps its own effects.
The experimental profile references sounds and textures from the MTS Official
Content Pack (`mtsofficialpack`); **install OCP for this branch's wheel effects
to work**. No OCP assets are included in Trin itself. Landing impact samples
are selected by the downward speed at ground contact, with per-wheel volume
caps and pitch variation.

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for version history.

## License & Credits

- Content and branding © TheOddlySeagull and contributors. All rights reserved unless otherwise stated.
- Immersive Vehicles by its respective authors.

## Community

- Discord: https://discord.gg/ujQR3wf
- Issues: Use this repo’s Issues for bugs and feature requests.

