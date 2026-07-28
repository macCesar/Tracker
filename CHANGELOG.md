# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> Entries before this file existed were reconstructed from the Git history. The
> only tagged release is `v1.0`; everything committed after it is listed under
> [Unreleased].

## [Unreleased]

### Added

- `NSLocationWhenInUseUsageDescription` to the iOS plist, required since iOS 11
  when requesting always-on location.
- Bottom navigation style for the Android `TabGroup`
  (`Ti.UI.Android.TABS_STYLE_BOTTOM_NAVIGATION`).
- German localization (`i18n/de`).
- Speed, duration and distance calculations, shown on the tracker and ride
  screens.
- `DB` helper library and total distance on the rides list.

### Changed

- Titanium SDK bumped from 7.2.0.GA to **13.4.0.GA**.
- iOS in-app browser switched from the removed `ti.safaridialog` module to
  `ti.webdialog` 4.0.0.
- Android theme now extends `Theme.MaterialComponents` instead of
  `Theme.AppCompat`.
- The app keeps tracking when sent to the background instead of stopping on
  exit.
- `ti.alloy` build plugin updated to the TiDev-maintained version: it now honours
  `--theme`, fails with a clear message when the Alloy CLI is missing, and no
  longer registers the removed `codeprocessor.pre.run` hook.
- Rides tab renamed to *Activity*; app renamed to Tracker.
- `crud` library renamed to `sql`.

### Fixed

- `require('utils')` resolved to the native `Ti.Utils` module instead of
  `app/lib/utils.js`, crashing the Settings screen with
  `utils.mdToAs is not a function`. Both `app/controllers/settings.js` and
  `app/lib/track.js` now use `require('/utils')`.
- The ride detail screen crashed with
  `undefined is not an object (evaluating 'Ti.UI.iPhone.ListViewStyle')`. The
  `Ti.UI.iPhone` namespace was removed from the SDK; the grouped ListView style
  is now `Ti.UI.iOS.ListViewStyle.GROUPED`.
- `UIStatusBarStyle` in the iOS plist held the location usage description
  (`Track your rides.`) instead of a status bar style constant; restored to
  `UIStatusBarStyleLightContent`.
- Transparent border on the tracker button so Android does not draw its default
  grey border.
- Deprecation warnings and the permission dialog shown when location access is
  missing.
- ListView height on Android.

### Removed

- Legacy Python 2 body of `plugins/ti.alloy/plugin.py`, unused since the Node.js
  based CLI.
- Dead Android-only code paths.

## [1.0.0] - 2016-04-14

Initial release, published as *G.O. Tracker 4 Compassion* on the App Store and
Google Play.

### Added

- GPS tracking of rides with start/stop control.
- Activity list of past rides, each with a map of the recorded route and a
  browsable list of individual data points.
- Settings screen with metric/imperial units.
- English and Dutch localizations.
- Android and iPhone builds.

[Unreleased]: https://github.com/FokkeZB/Tracker/compare/v1.0...HEAD
[1.0.0]: https://github.com/FokkeZB/Tracker/releases/tag/v1.0
