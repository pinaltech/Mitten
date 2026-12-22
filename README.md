<p align="center">
  <img src="assets/brand/icon.png" width="128" height="128" alt="Mitten app icon">
</p>

<h1 align="center">Mitten</h1>

<p align="center"><strong>Fast, private photos from your folders, Apple Photos, Immich and Nextcloud.</strong></p>

<p align="center">
  <a href="https://github.com/pinaltech/Mitten/actions/workflows/ci.yml"><img src="https://github.com/pinaltech/Mitten/actions/workflows/ci.yml/badge.svg?branch=dev" alt="Build"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-18b965" alt="License: MIT"></a>
  <a href="Cargo.toml"><img src="https://img.shields.io/badge/version-0.1.0-18b965" alt="Version"></a>
</p>

<p align="center">Made by <a href="https://pinal.tech">Pinal Technologies</a> with ❤️</p>

![Mitten's library: a grid of desert landscape photos with the sidebar showing Library, Videos, Favorites and Albums](docs/screenshots/library.png)

![A photo open in Mitten's viewer, with the info panel showing its date, camera, location and map](docs/screenshots/viewer.png)

<sub>Screenshots use generated sample photos.</sub>

Mitten is a fast, native photo library written in Rust with GPUI (the `gpui-pre` snapshot, as Picacho uses). It runs without Electron or a webview, and it browses the photos you already have where they already are, without copying originals. A quiet sidebar, an adaptive image grid, selection controls and a focused viewer take inspiration from Photos on macOS, with light and dark palettes and a choice of accent colors.

## Install

**Linux:** Mitten's Flatpak repository has x86_64 and aarch64 builds:

```sh
flatpak install --from https://linux.repo.pinal.tech/mitten/tech.pinal.mitten.stable.flatpakref
```

For betas, use `tech.pinal.mitten.beta.flatpakref`. To add the repository
alone: `flatpak remote-add mitten https://linux.repo.pinal.tech/mitten/mitten.flatpakrepo`.
Each [GitHub release](https://github.com/pinaltech/Mitten/releases) also has
the `.flatpak` bundles.

The Flatpak can read your Pictures folder; any other folder is granted when you
choose it in the file dialog. On macOS and Windows, build from source for now.

## Build

Requirements: Rust 1.96 or later. Cargo fetches [DesertUI](https://github.com/pinaltech/DesertUI) itself (its `gpui-pre` branch, until that is merged). On macOS, Xcode with its command-line tools; they provide clang and the Photos SDK. Runtime Metal shaders need no extra Metal toolchain download. Server credentials are kept in the system keychain on each platform: macOS Keychain, Windows Credential Manager, or the Secret Service (GNOME Keyring, KWallet) on Linux.

Run from source:

```sh
cargo run --locked
```

Create a Finder-launchable macOS application bundle:

```sh
scripts/bundle-macos.sh
open target/Mitten.app
```

The bundler builds into `target` unless `CARGO_TARGET_DIR` is set, and creates `target/Mitten.app`. It is a development build: it does not install, sign or notarize the app. To regenerate the icon from `assets/brand/mitten.svg`:

```sh
swift scripts/icon.swift /tmp/Mitten.iconset
iconutil -c icns /tmp/Mitten.iconset -o assets/brand/AppIcon.icns
```

## Connect photos

Choose a library from the welcome screen, or drop a local folder into the empty window. Add more from the library switcher at the top of the sidebar; each keeps its own favorites, albums and cache.

| Library      | Connection                                                    | Photos                                                         |
| ------------ | ------------------------------------------------------------- | -------------------------------------------------------------- |
| Pinal Photos | Sign in with Pinal in your browser                            | Your Pinal library, also at [photos.pinal.tech](https://photos.pinal.tech) |
| Local folder | Choose an existing folder                                     | Originals stay in place; changes are found every five seconds  |
| Apple Photos | macOS Photos permission                                       | Read through PhotoKit; albums sync one way                     |
| Immich       | Server URL and API key                                        | Favorites, descriptions and albums sync both ways              |
| Nextcloud    | Server URL, username, app password and an optional folder     | Read through WebDAV with Nextcloud's preview service           |

Originals are never rewritten. Favorites, captions, albums and Recently Deleted are stored by Mitten on this device, except in Immich, where they are written to the server.

## Pinal Photos sign-in

Mitten signs in to Pinal as an ordinary public developer app, like Picacho: in
the browser with PKCE, answered on `http://127.0.0.1/callback`, or for the
bundled macOS app through `https://accounts.pinal.tech/native/callback`, which
opens `mitten://`. Its refresh token is kept in the system keyring. Override
the defaults at build or run time for development:

| Variable | Default |
| --- | --- |
| `MITTEN_PINAL_CLIENT_ID` | `pnl_xlabeTOTOtwogPMJ` |
| `MITTEN_PINAL_ACCOUNTS` | `https://accounts.pinal.tech` |
| `MITTEN_PINAL_PHOTOS` | `https://photos.pinal.tech` |

## In the browser

Mitten also runs in the browser: compiled to wasm, drawn by GPUI on WebGPU (WebGL 2 where WebGPU is missing), on a library served by the page's own site. See [web/README.md](web/README.md) to build it and embed it in a site. [photos.pinal.tech](https://photos.pinal.tech) is one such site, for anyone signed in to Pinal; its Worker and page live outside this repository.

## Releasing

Work happens on three branches, as in Picacho:

- **dev**: where changes land. Pushes and pull requests run the tests; pull
  requests that touch the packaging also build the Flatpak without publishing.
- **beta**: the rolling beta. Every push builds and publishes the Flatpak
  `beta` branch and the GitHub pre-release `beta-build`, replacing the last
  one. Beta builds have no version number; they call themselves "Beta Build".
- **stable**: releases, and the default branch. It takes changes only through
  pull requests, which can merge once the tests pass and the version is new.
  Merging publishes Cargo.toml's version and tags it `vX.Y.Z`.

To release, on a branch for the pull request into stable:

1. Set a new version in `Cargo.toml` and `native/Info.plist`, and move
   CHANGELOG.md's **Unreleased** notes under `## [X.Y.Z] - YYYY-MM-DD`.
2. Open the pull request into `stable`. Its "Stable version" check fails
   while `vX.Y.Z` already exists.

`.github/workflows/release.yml` builds and publishes both channels. It
publishes to Cloudflare R2 (`mitten/` in the bucket `linux-repository`, served
at linux.repo.pinal.tech) and needs these repository secrets: `R2_ACCOUNT_ID`,
`R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` and `FLATPAK_GPG_PRIVATE_KEY`.

## Documentation

- [Using Mitten](docs/USAGE.md): the gallery, viewer, shortcuts, sync behavior and where data is stored
- [Architecture](docs/ARCHITECTURE.md): storage, sources, caching and platform builds
- [Verification](docs/VERIFICATION.md): checks that have been run
- [Gallery transitions](docs/GALLERY_TRANSITIONS.md) and [drag export](docs/DRAG_EXPORT.md): implementation notes
