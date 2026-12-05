<p align="center">
  <img src="assets/banner-changelog.svg" alt="Changelog: every release of swift-app-bundler, newest first." width="100%">
</p>

All notable changes to this project are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [0.1.2] - 2026-12-05

### Changed

- `swift-app-bundler release` packs the disk image with `diskutil image create from` instead of
  `hdiutil create`, which macOS 27 deprecates and warns about on every run.

## [0.1.1] - 2026-12-05

### Fixed

- `swift-app-bundler release`: hdiutil gets three tries, five seconds apart, before the disk image
  counts as failed, and its own error message now shows instead of only "could not be packed".

## [0.1.0] - 2026-12-01

### Added

- `swift-app-bundler build`: release binary, Info.plist, translations, icon from a picture or a
  command, app extensions in PlugIns, signature with the hardened runtime; `--install` copies the
  app to ~/Applications.
- `swift-app-bundler release`: a signed disk image with the app, a link to Applications and extra
  folders, notarized with a Developer ID and a notary profile.
- `swift-app-bundler identity`: a self-signed identity in its own keychain, trusted for code
  signing, with its settings in local.mk.
- `swift-app-bundler.toml` for the app's name, product, parts and extensions.

[0.1.2]: https://github.com/Robertwlt03/swift-app-bundler/releases/tag/v0.1.2
[0.1.1]: https://github.com/Robertwlt03/swift-app-bundler/releases/tag/v0.1.1
[0.1.0]: https://github.com/Robertwlt03/swift-app-bundler/releases/tag/v0.1.0

<p align="center">
  <img src="assets/banner-footer.svg" alt="swift-app-bundler, free and open source by Robert Walter" width="480">
</p>
