# QuickLook Pro Core

**English** | [简体中文](README.zh-CN.md)

Shared core library for the QuickLook Pro plugin suite for [QuickLook](https://github.com/QL-Win/QuickLook) on Windows:

- [Photo Pro](https://github.com/Chenghao999/quicklook-photo-pro)
- [Video Pro](https://github.com/Chenghao999/quicklook-video-pro)
- [Audio Pro](https://github.com/Chenghao999/quicklook-audio-pro)

## Contents

- `MediaPreview.Core`: video/audio format routing (`MediaFormats`), UI language detection and `Translations.config` loader (`UiLanguage`, `UiLanguageDetector`), translation keys (`LocKeys`), external subtitle discovery and SRT/WebVTT/ASS parsing (`SubtitleSidecar`), external LRC lyrics parsing (`LyricsSidecar`), GPS coordinate parsing (`GeoCoordinates`).
- `QuickLookPro.Geo` (`GeoGeocoder`, `GeoPlace`, `GeoLanguage`, GeoNames dataset `Geo/geo-data.bin.gz.part*` and `tools/geonames/build_geo_data.py`): offline reverse geocoding used by Photo Pro and Video Pro (English names by default, Chinese for China / Hong Kong / Macao / Taiwan in Chinese UI).

Both are published as NuGet packages (`QuickLookPro.Core`, `QuickLookPro.Geo`) to GitHub Packages.

## Licence

GNU GPL v3.0 — see [LICENSE](LICENSE).
