# Changelog

本文件记录版本更新历史，格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

> 从 notPipeWatch `0.10.0dev` 起，播放器部分抽成本仓库；主工程通过 `project(':player')` 引用。

## [0.1.0] - 2026-12-19

### Added
- **`PlayerActivity`**：全屏播放页。传入 URL 立即起播；退出时把当前进度放进结果（`RESULT_POSITION`），宿主可据此续播。
- **表冠与按键**：转动表冠前后 5 秒；返回键、菜单键、表冠主键（`KEYCODE 285`）退出播放。
- **`PlayerControls`**：自绘控制层。
  - 进度条 + 时间码（`m:ss` / `h:mm:ss`）；
  - 播放 / 暂停；
  - 倍速对话框：0.5× / 0.75× / 1× / 1.25× / 1.5× / 2×；
  - 左上角关闭；
  - 手势：单击显隐控制条（播放中 3.5 秒自动隐藏）、双击播放暂停、左右拖动 ±120 秒快进快退、长按临时 2×；
  - 表冠：`seekBy(int)`，一格 5 秒。
- **`PlayerIcons`**：用 `Path` 现画播放 / 暂停 / 关闭图标，兼容 `minSdk 14`（不依赖 `VectorDrawable`）。
- **`PlaybackSpeed`**：倍速兼容层，把 API 23 的 `PlaybackParams` 隔离在独立类里，避免低版本校验期 `VerifyError`。
- **五语种字符串**：简体中文 / 繁體中文 / English / Español / Русский。
- 沉浸式全屏主题、屏幕常亮、加载中的进度指示。

### Notes
- 零依赖：只使用 Android framework，不引 AppCompat / Media3。
- `minSdk 14`、`compileSdk 33`、`targetSdk 26`。
- 与 notPipeWatch `0.10.0dev` 配套发布：视频页播放区改为只显示封面，点击封面经解析后进入本播放页。
