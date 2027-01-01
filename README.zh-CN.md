# QuickLook Pro Core

[English](README.md) | **简体中文**

QuickLook Pro 插件系列（Windows [QuickLook](https://github.com/QL-Win/QuickLook)）的共享核心库：

- [Photo Pro](https://github.com/Chenghao999/quicklook-photo-pro)
- [Video Pro](https://github.com/Chenghao999/quicklook-video-pro)
- [Audio Pro](https://github.com/Chenghao999/quicklook-audio-pro)

## 内容

- `MediaPreview.Core`：视频/音频格式路由、界面语言检测与 `Translations.config` 加载、翻译键、外部字幕发现与 SRT/WebVTT/ASS 解析、外部 LRC 歌词解析、GPS 坐标解析。
- `QuickLookPro.Geo`（`GeoGeocoder`、`GeoPlace`、`GeoLanguage`、GeoNames 数据集 `Geo/geo-data.bin.gz.part*` 与 `tools/geonames/build_geo_data.py`）：Photo Pro 与 Video Pro 共用的离线逆地理编码（默认英文地名，中文界面下中国 / 港澳台显示中文）。

两者均以 NuGet 包（`QuickLookPro.Core`、`QuickLookPro.Geo`）发布到 GitHub Packages。

## 许可证

GNU GPL v3.0 — 见 [LICENSE](LICENSE)。
