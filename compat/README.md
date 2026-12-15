# 兼容版（compat）· 预留位置

本目录为**兼容版**（Android 5+，View + RecyclerView 实现）保留的发布通道位置，与高配版 `high/` 完全独立。

| 项目 | 值 |
|---|---|
| variant | `compat` |
| 包名 | `rocks.aston.hongguo.native.compat` |
| minSdk | 21 |
| 更新清单（待添加） | `compat/update.json` |
| APK 命名（约定） | `hongguo-tv-compat-<version>.apk` |
| 源码分支（约定） | `compat`（由 `main` 高配版分支衍生，共用 `core:*` 模块） |

发布时按与高配版相同的清单 schema 1 写入 `compat/update.json`，字段中 `variant` 必须为 `"compat"`，`package_name` 必须为 `rocks.aston.hongguo.native.compat`。

在此之前，兼容版清单地址暂不可用，兼容版客户端不会被误提示更新。
