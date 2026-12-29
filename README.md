# hongguo-tv-releases

红果短剧 TV **原生重构版**的发布产物仓库：APK 安装包、更新清单（manifest）与校验文件。

- 源码仓库（`main` = 高配版，`compat` = 兼容版）：<https://github.com/qqw5102433/hongguo-tv-perf>
- 完整开发文档：源码仓库内 `DEVELOPMENT.md`

## 版本通道

| 通道 | variant | 包名 | minSdk | 更新清单 | 状态 |
|---|---|---|---|---|---|
| 高配版（Compose for TV） | `high` | `rocks.aston.hongguo.native` | 23 | [`high/update.json`](high/update.json) | 已上线 **v0.1.21** |
| 兼容版（View + RecyclerView） | `compat` | `rocks.aston.hongguo.native.compat` | 21 | [`compat/update.json`](compat/update.json) | 已上线 **v0.1.21** |

两个通道包名、清单、APK 互相独立，可同机共存。应用内「设置 → 版本更新」按 `BuildConfig.VARIANT_ID`（`high` / `compat`）读取对应清单并校验包名/签名，不会串包。

## 下载

最新版见仓库右侧 Releases：

- 高配版 APK：`https://github.com/qqw5102433/hongguo-tv-releases/releases/download/v0.1.21/hongguo-tv-high-0.1.21.apk`
- 兼容版 APK：`https://github.com/qqw5102433/hongguo-tv-releases/releases/download/compat-v0.1.21/hongguo-tv-compat-0.1.21.apk`

安装前请校验 SHA-256（同时见 Release 内的 `SHA256SUMS.txt` 与 `high/update.json`、`compat/update.json`）。

### 签名证书

所有正式包由同一官方密钥签名（RSA 4096 / SHA256withRSA / 100 年 / CN=Mr.zheng），用于应用内更新的签名校验，后续版本可原地覆盖升级：

```
SHA-256: B6:C7:0E:0E:BE:56:20:93:16:32:12:8B:A4:4F:5D:E0:58:43:3F:AE:AB:14:CC:4C:3C:B1:EF:4E:38:9E:B6:A6
```

> 官方密钥仅保存在源码仓库的 GitHub Actions Secrets 中（`ANDROID_KEYSTORE_BASE64` / `ANDROID_KEYSTORE_PASSWORD` / `ANDROID_KEY_ALIAS` / `ANDROID_KEY_PASSWORD`），不会进入本仓库或源码仓库。

## 目录结构

```
high/update.json        高配版更新清单（schema 1）
compat/update.json      兼容版更新清单（schema 1）
README.md               本文件
```

APK 不直接提交到 git 工作树，而是作为 GitHub Release 附件上传。

## 更新清单协议（schema 1）

应用内「设置 → 版本更新」按以下顺序拉取清单（三路回退，均为 HTTPS 白名单域名）：

1. `https://raw.githubusercontent.com/qqw5102433/hongguo-tv-releases/main/<variant>/update.json`
2. `https://api.github.com/repos/qqw5102433/hongguo-tv-releases/contents/<variant>/update.json?ref=main`
3. `https://cdn.jsdelivr.net/gh/qqw5102433/hongguo-tv-releases@main/<variant>/update.json`

字段定义：

| 字段 | 类型 | 说明 |
|---|---|---|
| `schema` | int | 固定 `1` |
| `variant` | string | `high` 或 `compat`，必须与当前安装包一致 |
| `package_name` | string | 必须与当前安装包包名一致 |
| `version_code` | int | 严格大于当前安装包的 `versionCode` 才提示更新 |
| `version_name` | string | 展示用版本号，如 `0.1.0` |
| `min_sdk` | int | 高于设备系统版本时拒绝更新 |
| `size` | long | APK 字节数，下载后必须完全一致 |
| `sha256` | string | APK 的 SHA-256（64 位小写 hex） |
| `download_url` | string | APK 下载地址（必须位于 github.com / raw.githubusercontent.com / objects.githubusercontent.com / release-assets.githubusercontent.com / cdn.jsdelivr.net 且为 HTTPS） |
| `release_notes` | string | 更新说明（Markdown 文本） |
| `published_at` | string | ISO 8601 发布时间 |

客户端下载完成后会依次校验：字节数 → SHA-256 → APK 内包名 / versionCode / 签名证书集合与本机已安装应用一致，全部通过才拉起安装（`PackageInstaller`，失败回退系统安装器）。

## 发布新版本（维护者）

高配版：

1. 在源码仓库 `main` 更新 `versionCode` / `versionName`，提交并打 tag（如 `v0.1.3`）。
2. 源码仓库 Actions `Android High Release`：用官方密钥构建 R8 release、校验签名指纹、产出 `hongguo-tv-high-<ver>.apk` 与 `SHA256SUMS.txt`。
3. 在本仓库创建对应 Release（tag 与源码仓库一致），上传 APK 与 `SHA256SUMS.txt`。
4. 更新 `high/update.json` 中的 `version_code`、`version_name`、`size`、`sha256`、`download_url`、`release_notes`、`published_at`。
5. 真机验证「设置 → 版本更新 → 检查更新 → 下载 → 校验 → 安装」。

兼容版：

1. 在源码仓库 `compat` 更新 `versionCode` / `versionName`，提交并打 tag（`compat-v<ver>`，如 `compat-v0.1.3`）。
2. 源码仓库 Actions `Android Compat Release`（`.github/workflows/android-release-compat.yml`）：用官方密钥构建 R8 release、校验签名指纹与包名、产出 `hongguo-tv-compat-<ver>.apk` 与 `SHA256SUMS.txt`。
3. 在本仓库创建对应 Release（tag 用 `compat-v<ver>`，避免与高配版 `v<ver>` 冲突），上传 APK 与 `SHA256SUMS.txt`。
4. 更新 `compat/update.json`（字段同上）。
5. 真机验证「设置 → 版本更新 → 检查更新 → 下载 → 校验 → 安装」。

## 当前版本：高配版 v0.1.21 / 兼容版 v0.1.21

- 统一版号 0.1.21（versionCode 22）：高配版与兼容版同版本号同步发布（源码 tag：`v0.1.21` / `compat-v0.1.21`）。
- 首页预览 ↔ 全屏衔接：预览第 1 集未播完进入全屏继续当前进度；预览第 1 集已播完进入全屏直接播第 2 集；全屏看第 2 集及以后退出恢复「第 1 集已播完」封面+两按钮；再次进全屏仍直接播第 2 集；单集剧回退重播。
- 丝滑切集（高配）：双层快照上下推屏（手动下一集上滑、上一集反向、自动下一集仅上滑），300ms；抓帧 ≤400px 切完即回收、不静音；修复开弹幕黑屏（SurfaceView + PixelCopy）；自动切集发声门控（首帧后恢复声）；首页弹幕仅全屏态加载。
- HUD 与交互统一：首页焦点在播放器区按菜单键进全屏（仅此一处）；播放页 HUD 与首页统一（右上计数 22sp/15sp、互动三键圆钮、人气胶囊、简介 4 行、时间列 96dp、底部控制条 44+12+44）；全屏/退出全屏焦点保持在全屏键；兼容首页全屏 HUD 补齐（返回/已连接/真实集号/空闲隐藏）。
- 像素级排版与图标文案统一：四处计数/互动条/进度条/顶栏/已连接位置字号一致；全站黑体；图标路径与圆头圆角统一（点赞/评论/链接/暂停/选集/清晰度/弹幕/诊断/小窗/扫码）；下划线 Tab 外扩焦点环与排行榜分类位置修正；品牌粉统一 #F35D7B；文案（「已加入收藏」等）对齐。
- 全页面细节：打赏页禁获焦自动滚动、列表头部胶囊规格、历史/收藏说明与筛选胶囊配色、追更/新剧/排行 Tab 与海报网格、侧栏底部内距、设置页顶距、首页收藏/关注提示文案。
- 真机测试方案：新增 `docs/real-device-test-plan.md`（高配/兼容共用）。

## 历史版本

- 高配版 v0.1.15（versionCode 16）/ 兼容版 v0.1.17（versionCode 18）：修复更新缓存恢复未校验版本——覆盖安装新版后旧 prefs 清单与 cacheDir 旧包被误当成「可安装」，设置页出现「当前版本 x 却提示可安装旧版」；现仅当缓存清单 `versionCode > 当前版本` 才恢复，否则清理过期清单与旧包。
- 兼容版 0.1.15→0.1.16 更新链路已康佳 Android 5.1.1 真机实测通过（检查→jsDelivr 下载→校验→file:// 系统安装器「开始安装/继续安装」→ 已成功安装 → 0.1.16）。

- v0.1.12（versionCode 13）：与 0.1.11 内容相同，仅版本号 +1，用于更新模块「0.1.11 → 0.1.12」真实链路验证（0.1.11 = 安装链路加固第二版：println 阶段日志 + API<24 禁用 content:// 回退）。
- 高配版 v0.1.11（versionCode 12）：更新安装链路加固第二版——release 阶段日志同步 println（logcat `System.out` 可见 status/confirm/start ok|failed/notify）、`PENDING_USER_ACTION` 的 confirm 启动失败与非取消失败在 Android 6.0 及以下不再回退 `content://` 系统安装器（5.1 报 `Unsupported scheme content` 黑屏盖住确认页），改为回报状态复位提示可重试；0.1.10 已含检查更新两阶段竞速（api/raw 优先、CDN 兜底）与 0.1.9 全部内容。
- 兼容版 v0.1.11（versionCode 12）：同上安装链路加固（兼容版 `CompatUpdateInstallBridge` 同口径）+ 0.1.10/0.1.9 全部内容（Hisi AAC 软解优先、慢时钟看门狗、UI 密度归一化、TAB 居中、帧循环修复、撤销自动调音量、两阶段竞速）。
- 高配版 v0.1.10（versionCode 11）：0.1.9 的检查更新修复版——检查更新改两阶段竞速（`api.github.com` contents + `raw.githubusercontent.com` 并发优先，jsDelivr 仅兜底；修复 jsDelivr 对 `@main` 分支最长 12h 缓存导致新版本发布后误报「已是最新」）；其余同 0.1.9（弹幕平滑度/独立叠层/异步预渲染、2GB 缓存与 `.part` 预算、更新安装链路加固、返回保活、空源失败）。
- 兼容版 v0.1.10（versionCode 11）：0.1.9 的检查更新修复版（同上两阶段竞速）+ 0.1.9 全部低配适配修复（Hisi AAC 硬解卡死改软解优先、慢时钟看门狗、UI 密度归一化、首页 TAB 居中、弹幕帧循环停摆修复、撤销自动调音量）。
- 高配版 v0.1.9（versionCode 10）：弹幕平滑度与性能——关闭 Media3 自动帧率匹配回到 60Hz 合成、播放页弹幕独立 SurfaceView 叠层（净开销 ~17%→~7% 单核、gfxinfo 0 帧）、vsync 对齐 + 平滑 60fps 档/滞回降 30fps + 弹幕带裁剪 Surface、弹幕位图异步预渲染（按预算自适应）、去点赞尾缀/位图按文本复用/关采样过滤/满轨不丢/透明度零重建/LOW 位图预算 5MB（TCL 实测 60.6fps、0 jank、p95 5ms）；媒体缓存上限 2GB、`.part` 半成品计入缓存预算（超预算先清旧 `.part` 再 S3-FIFO）；更新检查三源并发竞速（修复卡「正在检查…」70s+）与安装链路加固（PackageInstaller 回调 Activity 中转/授权返回自动续装/取消复位/分阶段日志）；空播放源失败提示；追更列表滚动 + 找剧浏览态返回保活。
- 兼容版 v0.1.9（versionCode 10）：低配电视适配修复——Hisi AAC 硬解卡死（部分集 `Inner Buffer OVERFLOW` 不吐帧 → 播放停在 BUFFERING/画面冻/无声/弹幕停）改音频软解优先（按解码器名前缀判定 `OMX.google.`/`OMX.ffmpeg.`/`c2.android.`）；播放页慢时钟看门狗；UI 密度归一化（1080p→2.0，界面/字体/图标放大对齐高配）；首页顶部 TAB 胶囊内容区居中；弹幕帧循环停摆修复；撤销自动调高系统媒体音量（仅静音提示）；同步弹幕平滑度/异步预渲染预算自适应/`.part` 预算/更新三源竞速与安装链路加固。
- 高配版 v0.1.8（versionCode 9）：对齐官方手机端推荐/弹幕算法 + 弹幕/播放器渲染对标 B 站 + 预取和边播边存提速 + 首页去合集——（下文历史记录保留）。

- 高配版 v0.1.8：对齐官方手机端推荐/弹幕算法 + 弹幕/播放器渲染对标 B 站 + 预取和边播边存提速 + 首页去合集——推荐流带持久化已曝光过滤（`ExposureStore` 72h + `filter_ids`/`rec_filter_info_list`/`refresh_action_info`/`top_tab_extra`，每次打开/换一批内容都不同）、弹幕按 cursor 翻完 64s 窗口整集拉取 + 热评转弹幕补量（<60 条取热评前 40 条错峰注入）、首页去掉「合集」TAB（关注/漫剧/真人剧/推荐+换一批）、整集预下载波次并行分片（≤4 块 512KB 并行 Range，HIGH 不限速/4 并发、MID 6MB/s/3 并发）、批量播放模型预取（`multi_video_model/player/v1` 预取下下集）、互动/弹幕/评论并行预取、弹幕层 ~30fps 绘制节流（TV 实测弹幕开启 CPU 93%→63% debug）、hero 解码器半释放异常重建 ExoPlayer、诊断面板显示真实解码分辨率、修复空闲补全被提前取消（`prefetchGen` 代际号）；弹幕引擎对标 B 站 DFM（整条预渲染位图 LRU 缓存 3/6/10MB + 档位密度 320/200/150ms + 帧耗时 EMA 自适应降密降帧 + 全屏 10 轨/防追尾校验）；播放器分级缓冲（起播 500/700ms、最大蓄水 30s/16s、重缓冲 1.5s）。
- 兼容版 v0.1.8（versionCode 9）：与高配同步全部 core 优化；兼容版专属适配：首页去「合集」胶囊（关注45/漫剧36/真人剧39/推荐16）与曝光过滤、播放页批量模型预取 + 元数据并行预取、弹幕层节流、预取代际号修复。


- 高配版 v0.1.7：缓存/磁盘/数据加载治理 + 交互提示对齐——边播边写透缓存（512KB 对齐分块/meta v2/播完升级完整 mp4/半成品续播）、下一集头部预取与缓冲健康门控限速补全、三水位媒体预算（低配 256MB/中配 512MB/高配 12GB，受剩余空间 12% 扣减）、S3-FIFO 淘汰默认开、索引二进制 v2、解密 1MB 批处理；DataCache LRU、SWR 先旧值后刷新默认开、repo 单飞、冷启首页快照（≤12部/≤300KB/24h）、推荐流 JsonReader 流式解析默认开（异常回退）、封面键去签名 query+尺寸分桶+预热、Baseline Profile；首页默认焦点落顶部「推荐」、仅头部 TAB 上下切剧、换一批→点赞→收藏→评论→全屏焦点链、合集左键回导航栏；首页/榜单/历史/收藏/找剧/追更 3 分钟返回保活；全屏/弹幕/点赞/收藏/倍速/清晰度提示补齐；音量键交还系统（修复电视媒体音量调不动/无声）；首页 hero 残影修复；与兼容版同步 0.1.7。
- 兼容版 v0.1.7：与高配同步全部 core 优化；专属修复：海报不显示（Coil load 重载误用）改标准 load+显式 360×480、首页 hero 改 texture_view 修复残影、列表 DiffUtil/stableIds/粗体守卫/安全 RecycledViewPool、榜单/历史/收藏/上新/找剧/追更返回滚动恢复、首页推荐流无限加载对齐高配（首屏预取下一页/池尾续拉/播完自动接播补页/计数带+/换一批 forceRefresh）、冷启首页快照、默认焦点顶部推荐与顺时针焦点链、操作提示补齐、音量键交还系统；与高配版同步 0.1.7。

- 兼容版 v0.1.6：弹幕加载对齐原版 30 秒窗口滚动节奏——每 30s 一窗（进入新窗口请求当前窗+预取下一窗，start=窗口起点、duration=视频真实总时长未知600s，按 [start,start+30s) 过滤，片尾外窗口不发请求）；切窗只替换待发队列（≤90 条）保留正在飞行弹幕、不重置进度/节流；页面仅保留当前与下一窗口数据（内存恒定）；修复 10 分钟后无弹幕、密集弹幕前 90 条后段空白、短剧首包发完断档；稳态 500ms 轮询仅一次整数比较，适配康佳等低配电视；与高配版同步 0.1.6。
- 高配版 v0.1.6：播放页弹幕同步改为 30s 窗口滚动加载（每窗 1 请求+预取下一窗、只留当前/下一窗缓存、真实总时长）；`DanmakuEngine` 切窗不重启/不闪屏（rememberUpdatedState 只换待发队列）、shownKeys 防重复发射、空闲 200ms 低频等待不退出循环；弹幕层空窗口常驻挂载；首页 hero 原已 30s 窗口化保留；与兼容版同步 0.1.6。
- 兼容版 v0.1.5：修复真机「下载校验失败 Trust anchor（Let's Encrypt 根证书老系统缺失）」「下载/重试下载按钮无法选中（焦点被甩回侧栏）」「清理缓存残留 0.1MB（Coil journal 元数据/索引落盘竞态）」「边播边下播放中/自动下一集卡住（去 If-Range 防 CDN 返 200、分片重试、URL 刷新容忍 ETag 变化、队列 Job pin、启动 8s/卡顿 12s 原位重载看门狗）」；更新包证书读取三路兜底；与高配版同步 0.1.5。
- 高配版 v0.1.5：修复老系统应用内更新 TLS 信任锚失败（内置 ISRG Root X1 / USERTrust ECC / Sectigo R46 根证书兜底，系统 TrustManager 优先）与 APK 证书读取兜底（signingInfo/apkContentsSigners/signatures）；与兼容版同步 0.1.5。
- 高配版 v0.1.4：修复电视真机切集卡顿/卡死（R6）——整集解密 1MB 连续批处理消除逐样本随机 I/O 风暴、预取后台线程优先级与空间门槛（可用 <64MB 才跳过、预算下限 96MB、下载保留 32MB）、StreamProxy 索引/换源全步骤可取消、PlayerScreen 切集闭包修复、DanmakuLayer FontMetrics 复用与空重绘门控；与兼容版同步版本号 0.1.4。
- 兼容版 v0.1.4（重发，与高配版同步版本号 0.1.4 / versionCode 5）：含真机弹幕卡顿/掉帧修复（逐帧重绘 + seek 回退唤醒 + 热路径去分配）+ 同步高配 R6（整集预取解密 1MB 批处理消除切集卡顿、预取后台优先级与空间门槛、StreamProxy 可取消）+ 播放页自动下一集不再唤醒控件/整集与边播边存双模式预挂原生队列/未挂队列冷回退与手动上下集原位换源（不重建整页、手动才弹虚影、自动清虚影与旧弹幕）/切集后互动计数与历史上下文刷新。
- 兼容版 v0.1.3（首个正式版）：View + RecyclerView 实现（Android 5.0+，minSdk 21），功能与高配版逐项对齐（首页 Hero / 找剧与扫码搜索 / 排行榜与雷达 / 新剧与日历 / 历史收藏与专辑 / 追更预约 / 登录设置 / 播放器全链路 / 应用内更新）；多轮 UI、焦点与播放对齐，以及低端老设备全量风险治理（设备分档、StreamProxy 解密缓冲 64KB 分段、JSON 深度上限、存储与响应限长、切后台进度快照）；官方密钥 R8 签名，包名 `rocks.aston.hongguo.native.compat` 可与高配版同机共存。
- 高配版 v0.1.3：播放器资源/缓存/磁盘治理——整集预取可取消+空间护栏、缓存预算按剩余空间/档位自适应+TTL 1h、StreamProxy 全档位 trim/退出释放+prefix 3MB、sidecar 8MB/24MB 限容与启动清孤儿、Mp4Cenc 边界校验防 OOM、设置页「缓存管理」统计+一键清理、hero 本地文件 pin、Coil 缓存分档。
- v0.1.2：恢复在线播放并适配上游播放协议改版（7.4.7.32 画像 / Medusa 369 / 完整设备信封 / `video_model/v1` 主协议 + 多形态兜底）；新增协议远程配置 `protocol/high.json`（6h TTL 热更新）；完成全仓四轮风险修复（主线程 IO 清理、媒体缓存精确单飞、进度防抖合并落盘、页面级协程/Handler 清理、本地存储与网络响应限长、二维码异步解码等）。
- v0.1.1：播放器按键/焦点与全屏修复、首帧与切集加速、红果榜真实分页触底续页、追更页 4 项修复与手机端 do_action 追更写入、手机端新接口（评论 POST/收藏 info/最近观看/分类 landpage v1/关注频道）、Android 6+ 兼容与 Lint 清零。
- v0.1.0 原生重构首版：Kotlin 单进程 + Compose for TV + Media3，移除原版 Go 进程与 WebView。
- 桌面与内部 Logo 统一为官方图标；历史首屏快照秒开 + 云端并发刷新；全局模态焦点锁、reduced-motion 适配。
- 应用内更新链路：三路清单回退 → 下载进度 → SHA-256/签名校验 → 安装器兜底。
- 详情、播放、追更、预约（待上线 / 已上线 / 系列剧整部）、排行榜、新剧日历、历史、收藏、搜索、登录与设置全部可用。

## 播放协议远程配置（protocol/high.json）

高配版客户端启动时会异步读取 `protocol/high.json`（6 小时 TTL，失败静默回退内置默认配置），
用于在上游播放接口小幅调整（App 画像版本、Medusa 字段、播放端点/请求体形态/优先级）时
无需发版即可热更新。字段：

| 字段 | 说明 |
|---|---|
| `schema` | 固定 `1`，不支持的版本会被客户端拒绝 |
| `revision` | 配置修订号（仅用于日志/排障） |
| `medusa_field21` | V5 Medusa 明文 field21（当前 `369`，7.4.7.32 网络值） |
| `profile` | 官方 App 请求画像：`version_code/version_name/channel/device_type/device_brand/os_version/os_api/host_abi/ua` |
| `shapes[]` | 播放取源形态及顺序：`id`、`mode`（`vm`/`pre`/`v5p`/`v5`）、HTTPS `url`（仅允许 `*.fqnovel.com` / `*.snssdk.com`）、`device_level` |

安全约束：只接受 HTTPS 白名单域名、限制字段长度/取值范围、最多 12 条形态；解析或校验失败时客户端保留上一份有效配置或内置默认值。
