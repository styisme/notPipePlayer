# AI 生成声明

> **本仓库在 AI 辅助下完成。**

## AI 做了哪些

- 从 BiliClient 的 `PlayerActivity.java`（3105 行）里剥出播放相关部分，改写成手表的 `PlayerActivity`：ijk 初始化与选项、surface / texture 双通道、`changeVideoSize`（含圆屏内接矩形）、手势、进度定时器、倍速面板、表冠、退出回传进度。
- 复制并按 AGP 8 要求修补 `ijkplayer-java` 模块（补 `namespace`、去掉 manifest 的 `package`），把三个 ijk 原生库放进 `jniLibs`。
- 从 `activity_player.xml` 裁剪出 `watch_player.xml`。
- Gradle 脚本、主题、五语种字符串、文档。

## 人做了哪些

- 决定"直接复制哔哩终端播放器并修改，放进独立仓库"，而不是照着交互重写。
- 决定删掉弹幕 / 字幕 / 画质 / 分P / 互动 / 直播 / 听视频 / 电池等不需要的部分。
- 决定把视频页播放区缩成封面，点击封面才进全屏播放。
- 在真机上验收，汇报"播放器用不了、放不了视频"这类问题。
- 接受因此必须改用 GPL-3.0。

## 已知局限

- 构建与代码检查只在编译层面完成，**真机播放兼容性（不同机型的硬解、网络流）需要实机验证**。
- 原生库只有 `armeabi-v7a`，纯 64 位设备跑不起来。
- 表冠依赖设备上报 `SOURCE_ROTARY_ENCODER`。
