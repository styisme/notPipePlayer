# 第三方组件声明

本仓库以 [GNU GPL v3.0](LICENSE) 发布，**包含**来自 GPL 授权项目的代码，明细如下。

## 主要来源：哔哩终端 BiliClient

- 上游：https://github.com/huanli233/BiliClient
- 许可：GNU General Public License v3.0
- 取用范围：
  - `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.java` → 本仓库的 `PlayerActivity.java`（裁剪 + 手表适配）
  - `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/ScaleGestureDetector.java`、`ViewScaleGestureListener.java` → 同名文件（仅改包名）
  - `app/src/main/res/layout/activity_player.xml` → `watch_player.xml`（裁剪）
  - `app/libs/armeabi-v7a/lib{ijkplayer,ijkffmpeg,ijksdl}.so` → `player/src/main/jniLibs/armeabi-v7a/`
  - 其内置 `ijkplayer-java` 模块 → `ijkplayer-java/`

因取用上述代码，本仓库整体按 GPL-3.0 分发。逐项对照见 [docs/ATTRIBUTION.md](docs/ATTRIBUTION.md)。

## ijkplayer

- 上游：https://github.com/bilibili/ijkplayer （LGPL-2.1+；BiliClient 分发的打包版本按 GPL-3.0）
- 取用范围：`ijkplayer-java`（Java 层）与 `libijkplayer.so` / `libijkffmpeg.so` / `libijksdl.so`（原生层），均为原样复制。

## Android Framework

`View`、`SurfaceView`、`TextureView`、`AudioManager` 等系统 API 属于 Android Open Source Project（Apache-2.0），本仓库只做调用，未内联其代码。

## 联系方式

与授权相关的问题请在本仓库或主工程 [notPipeWatch](https://github.com/styisme/notPipeWatch) 开 issue。
