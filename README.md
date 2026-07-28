# Tracker

A GPS ride tracker for iOS and Android, built with the [Titanium SDK](https://titaniumsdk.com) and [Alloy](https://github.com/tidev/alloy).

Record a ride, then review it on a map or step through every individual data point the GPS produced. Everything is stored locally in SQLite — there is no backend.

![Screenshots](docs/assets/screenshots.png)

## About this fork

The app was originally written in 2016 by [Fokke Zandbergen](https://github.com/FokkeZB) as an open-source sample app ([FokkeZB/Tracker](https://github.com/FokkeZB/Tracker)) to raise funds for Compassion. It was published on both stores as *G.O. Tracker 4 Compassion*; those listings are no longer available.

This fork brings the project back to life on a current toolchain: Titanium SDK 13.4.0.GA instead of 7.2.0.GA, with the APIs and modules that were removed along the way replaced. See [CHANGELOG.md](CHANGELOG.md) for the full list.

## Features

- Start and stop tracking a ride.
- Keeps recording while the app is in the background.
- Live speed, average speed, distance and duration on the tracking screen. The displayed speed falls back to zero when no new GPS fix arrives within `msToPause`.
- Activity list of past rides, showing total distance.
- Per ride: a map of the recorded route and a browsable list of raw GPS data points.
- Metric or imperial units, defaulting to the device locale.
- English, Dutch and German localizations.

## Requirements

| | |
|---|---|
| Titanium SDK | `13.4.0.GA` (set in `tiapp.xml`) |
| Titanium CLI | `npm i -g titanium` |
| Alloy CLI | `npm i -g alloy` |
| Xcode | for iOS builds |
| Android SDK | for Android builds |

### Native modules

Neither module ships with the SDK. Download the release from TiDev and extract it into `~/Library/Application Support/Titanium/modules/`, or into a `modules/` folder in this project.

| Module | Platforms | Source |
|---|---|---|
| [`ti.map`](https://github.com/tidev/ti.map) | iOS, Android | Map view and route polylines |
| [`ti.webdialog`](https://github.com/tidev/ti.webdialog) `4.0.0` | iOS | In-app browser for links on the Settings screen |

## Building

```bash
git clone https://github.com/FokkeZB/Tracker.git
cd Tracker

ti build -p ios              # simulator
ti build -p android          # emulator or connected device
```

Alloy compiles automatically through the bundled `ti.alloy` build plugin — there is no separate `alloy compile` step.

### Google Maps API key

`tiapp.xml` contains a Google Maps v2 API key registered for the app id `nl.fokkezb.tracker` and the **Titanium development keystore**. It works for development builds only. For your own release build, register a key for your app id and signing certificate and replace the `com.google.android.maps.v2.API_KEY` meta-data value.

## Project structure

```
app/
├── controllers/     index, tracker, rides, ride, data, datapoint, map, settings
├── views/           matching XML views + partials/ (map, listTemplate)
├── styles/          TSS
├── models/          ride, data — Backbone models on a SQLite sync adapter
├── lib/
│   ├── track.js     tracking state machine, geolocation listeners
│   ├── calc.js      distance, speed and duration math
│   ├── units.js     unit conversion and locale-aware formatting
│   ├── sql.js       SQL helpers
│   ├── DB.js        database helper
│   ├── properties.js  typed wrapper over Ti.App.Properties
│   ├── permissions.js location permission requests
│   ├── icons.js     Font Awesome glyph map
│   └── utils.js     guid + Markdown-to-AttributedString
├── i18n/            en, nl, de
├── assets/          app icons, tab icons, FontAwesome.otf
├── platform/        Android theme resources
└── config.json      brand colors, tracking thresholds, defaults
```

`app/config.json` holds the tuning constants — `minUpdateDistance`, `trackDelta`, `pointDelta`, `msToPause` — plus the brand palette exposed as `Alloy.CFG.colors`.

## Articles

The original author documented two patterns from this codebase:

- [How to target more devices with less icons & launch images](docs/icons-launch-images.md)
- [How to protect your global scope and still share variables](docs/global-scope.md)

Both predate the SDK 13 update and describe the code as it was in 2016.

## License

MIT — Copyright (c) 2016 Fokke Zandbergen. See [LICENSE](LICENSE).

The license requires that the copyright notice, including the link it contains, is kept in all copies or substantial portions of the software.
