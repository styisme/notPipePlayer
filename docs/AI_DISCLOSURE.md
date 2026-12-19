# AI 生成声明

> **本仓库由 AI 辅助生成。**

## AI 做了哪些

- 全部 Java 源码：`PlayerActivity`（起播、表冠、按键、结果回传）、`PlayerControls`（进度条、播放暂停、倍速、手势、控制条显隐）、`PlayerIcons`（`Path` 画图标）、`PlaybackSpeed`（倍速兼容层）。
- Gradle 脚本、Manifest、主题、五语种字符串。
- 本套文档（中英文 README、NOTICE、docs）。

## 人做了哪些

- 决定"播放器单独开仓库、用 MIT、不复制 GPL 代码"这个方向。
- 决定播放页要做什么：只留封面、点一下直接全屏、退出带回进度、表冠接进度。
- 在真机（手表）上验收播放、手势与性能，给出 bug 反馈。

## 已知局限

- 本仓库的构建与代码检查在 CI/本地编译层面完成，**真机播放兼容性（不同机型的硬件解码、网络流）需要实机验证**。
- 倍速依赖 `MediaPlayer.setPlaybackParams`，只有 API 23+ 才能用；低版本入口自动隐藏。
- 表冠支持依赖设备上报 `SOURCE_ROTARY_ENCODER`，不支持的手表只能用拖动或进度条。
