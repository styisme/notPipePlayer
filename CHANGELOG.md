# Changelog

本文件记录版本更新历史，格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

> 从 notPipeWatch `0.10.0dev` 起，播放器部分抽成本仓库；主工程通过 `project(':player')` 引用。

## [0.2.0] - 2026-12-20

播放器实现整体**换成哔哩终端 BiliClient 的移植版**，仓库许可随之从 MIT 改为 GPL-3.0。

### Changed
- **播放内核换成 ijkplayer**：不再是 `VideoView` / `MediaPlayer`。`ijkplayer-java` 模块与 `libijkplayer.so` / `libijkffmpeg.so` / `libijksdl.so`（`armeabi-v7a`）从 BiliClient 原样复制。
- **`PlayerActivity` 按 BiliClient 的 `PlayerActivity` 重写**：
  - 沿用它的整套 ijk 选项（`mediacodec`、`framedrop 4`、`start-on-prepared`、`soundtouch`、`reconnect`、15MB 缓冲、`flush_packets` 等）；
  - surface 处理改为「`SDK < 26` 用 `TextureView`，否则 `SurfaceView`，surface 就绪后才 `prepareAsync()`」；
  - `changeVideoSize()` 保留等比适配与**圆屏内接矩形**两套算法；
  - 手势照搬：双指缩放 1×–5×、单/双指拖移（带边界钳制）、双击复位缩放 / 播放暂停、长按临时 3×；
  - 进度 250ms 定时器、`secondaryProgress` 缓冲显示、倍速面板（0.5×–3.0× 八档）、循环开关。
- **控制层改为 XML 布局**（`watch_player.xml`，从 `activity_player.xml` 裁剪），不再用代码拼控件。
- **许可**：MIT → GPL-3.0（复制 GPL 代码的必然结果），`README` / `NOTICE` / `docs/ATTRIBUTION.md` 全部重写。

### Removed
- `PlayerControls.java`、`PlaybackSpeed.java`（旧的自行实现，已被移植版取代）。
- 弹幕、字幕、画质、分P、互动视频、直播、听视频、电池 / 在线人数、EventBus、B 站网络接口等上游业务代码。

### Known issues
- 只有 `armeabi-v7a` 原生库，纯 64 位设备无法运行。
- 真机播放未验证（本次只有编译验证）。

## [0.1.0] - 2026-12-19

### Added
- 首个版本：MIT、零依赖、`VideoView` + `MediaPlayer` 的自行实现，`PlayerControls` / `PlayerIcons` / `PlaybackSpeed`，退出回传进度、表冠 ±5 秒、五语种。
