# 第三方组件与来源声明

本仓库以 [GNU GPL v3.0](LICENSE) 发布。其中包含来自其他 GPL 项目的代码，逐项列在这里。

| 组件 | 在仓库中的位置 | 上游 | 许可 | 说明 |
| --- | --- | --- | --- | --- |
| 播放页实现 | `player/src/main/java/io/github/gohoski/watchplayer/PlayerActivity.java` | [哔哩终端 BiliClient](https://github.com/huanli233/BiliClient) · `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.java` | GPL-3.0 | 上游 3105 行，含弹幕/字幕/画质/分P/互动/直播/听视频/电池等 B 站业务。本仓库保留播放内核接法、surface 处理、`changeVideoSize`（含圆屏算法）、手势、进度定时器、倍速面板，删除业务部分并按手表重写控制层。 |
| 播放页布局 | `player/src/main/res/layout/watch_player.xml` | BiliClient · `app/src/main/res/layout/activity_player.xml` | GPL-3.0 | 以该布局为蓝本裁剪（去掉弹幕层、字幕、画质/分P/互动卡片、电池与在线人数），尺寸按手表调整。 |
| 双指缩放识别 | `player/.../ScaleGestureDetector.java` | BiliClient 同名文件（其源头为 AOSP `frameworks/base/core/java/android/view/ScaleGestureDetector.java`） | GPL-3.0 / Apache-2.0（双许可，本仓库按 GPL-3.0 分发） | 仅改包名为 `io.github.gohoski.watchplayer`。 |
| 缩放监听 | `player/.../ViewScaleGestureListener.java` | BiliClient 同名文件 | GPL-3.0 | 同上，仅改包名。 |
| ijkplayer Java 层 | `ijkplayer-java/` | BiliClient 内置的 `ijkplayer-java` 模块（上游为 [bilibili/ijkplayer](https://github.com/bilibili/ijkplayer)） | GPL-3.0（上游 ijkplayer 为 LGPL-2.1+，BiliClient 内置版本按 GPL-3.0 分发） | 27 个 Java 文件原样复制；`build.gradle` 补了 AGP 8 需要的 `namespace`，manifest 去掉 `package` 属性。 |
| ijk 原生库 | `player/src/main/jniLibs/armeabi-v7a/lib{ijkplayer,ijkffmpeg,ijksdl}.so` | BiliClient · `app/libs/armeabi-v7a/` | GPL-3.0 / LGPL-2.1+ | 二进制原样复制，仅 `armeabi-v7a`。 |
| Android Framework | `View` / `SurfaceView` / `TextureView` / `AudioManager` 等 | Android Open Source Project | Apache-2.0 | 系统 API 调用，非内联代码。 |

## 本仓库自己写的部分

- `player/src/main/java/io/github/gohoski/watchplayer/PlayerIcons.java`：用 `Path` 现画播放 / 暂停 / 关闭图标，避免引入 `VectorDrawable`（API 21+）。
- `player/src/main/res/values*/strings.xml`：五语种文案。
- Gradle 脚本、主题、Manifest、文档。

## 许可结论（请不要误读）

- 本仓库**不是** MIT。曾有一版 MIT 的自行实现，后来按要求改成直接移植 BiliClient 播放器，MIT 声明随之作废。
- 主工程 `notPipeWatch` 通过 `project(':player')` 链接本库，分发时整体按 GPL-3.0 处理，其 `LICENSE` 已同步改为 GPL-3.0。
- 主工程业务层另有来源（[gohoski/notPipe](https://github.com/gohoski/notPipe)，WTFPL v2），与本仓库无关，声明在主工程的 `NOTICE.md`。
- 二次分发时请保留本文件、`LICENSE` 与各文件内的来源注释。GPL-3.0 要求提供对应源码。
