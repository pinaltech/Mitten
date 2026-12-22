# Changelog

All notable changes to Mitten are recorded here. Each release's section is
its release notes: on GitHub and in the Flatpak's metainfo. Versions follow
[Semantic Versioning](https://semver.org). The rolling beta has no version or
section of its own.

Add changes under **Unreleased**; in the pull request that releases `X.Y.Z`
into the stable branch, rename it to `## [X.Y.Z] - YYYY-MM-DD` and set the
same version in `Cargo.toml` and `native/Info.plist`.

## [Unreleased]

## [0.1.0] - 2026-12-22

The first release.

### Added

- A photo library for local folders, Apple Photos (on macOS), Immich,
  Nextcloud and Pinal Photos, with favorites, captions and albums. Originals
  are never rewritten.
- Linux builds for x86_64 and aarch64 in Mitten's Flatpak repository, with a
  stable and a beta branch.

### Changed

- On Linux, credentials are kept in the Secret Service (GNOME Keyring,
  KWallet) instead of the kernel keyring, which forgot them at restart and
  which Flatpak apps can't use. Libraries connected before need connecting
  again.
