**简体中文** | [English](README_EN.md)

# notPipePlayer

> notPipe 手表版用的全屏播放页。播放内核与交互**移植自哔哩终端（BiliClient）**的 `PlayerActivity`，按手表屏幕裁剪，只保留"把一路视频放出来"所需的部分。

[![Version](https://img.shields.io/badge/version-0.2.0-512BD4)]()
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Min SDK](https://img.shields.io/badge/minSdk-14-brightgreen)]()
[![Made with AI](https://img.shields.io/badge/made%20with-AI-FF6B6B)](docs/AI_DISCLOSURE.md)

---

## 这是什么

本仓库是 [哔哩终端 BiliClient](https://github.com/huanli233/BiliClient)（GPL-3.0）播放器的**移植版**：内核（ijkplayer）、`changeVideoSize` 的圆屏内接矩形算法、缩放拖动手势、长按 3×、进度定时器、倍速面板都取自它的 `com.RobinNotBad.BiliClient.activity.player.PlayerActivity`，然后删掉弹幕、字幕、画质、分P、互动视频、直播、听视频、电池等 B 站业务，换成给手表用的控制层。

因此**本仓库是 GPL-3.0**。这是复制 GPL 代码的必然结果：GPL 跟着代码走，不跟着仓库走——把代码搬到另一个仓库，那个仓库自己就是 GPL。主工程 [notPipeWatch](https://github.com/styisme/notPipeWatch) 链接本库，所以主工程也按 GPL-3.0 分发。来源与边界见 [docs/ATTRIBUTION.md](docs/ATTRIBUTION.md)。

谨以致谢 huanli233（哔哩终端作者）。

---

## ✨ 做了什么

- **ijkplayer 内核**：沿用 BiliClient 的整套 ijk 参数（`mediacodec`、`framedrop 4`、`start-on-prepared`、`soundtouch`、`reconnect`、15MB 缓冲、`flush_packets` 等），硬件解码 + 断流重连。
- **surface / texture 双通道**：`SDK < 26` 走 `TextureView`，其余走 `SurfaceView`，两条路都在 surface 就绪后才 `prepareAsync()`——这是 BiliClient 里"定时器等 surface"那段逻辑的等价改法。
- **圆屏适配**：`changeVideoSize()` 保留 BiliClient 的圆屏内接矩形算法
  \(\text{side}=\sqrt{\dfrac{w^2}{h^2/w^2+1}}\)，保证视频四角不被弧边切掉；方屏走等比适配。
- **手势**（照搬 BiliClient）：双指缩放 1×–5×、单/双指拖移（带 \(0.5\cdot w\cdot(\text{scale}-1)\) 边界钳制）、双击复位缩放 / 播放暂停、长按临时 3×、单击显隐控制条（4 秒自动隐藏）。
- **表冠**：转动 ±5 秒；表冠主键（`KEYCODE 285`）、返回键、菜单键退出播放。
- **控制层**：进度条（含 `secondaryProgress` 缓冲显示）、时间码、播放/暂停、倍速面板（0.5×–3.0× 八档）、循环开关、音量提示。
- **退出带回进度**：关掉播放页时把当前毫秒数放在结果里，下次从那里接着放。
- **听视频**：`EXTRA_AUDIO_ONLY=true` 时只出声——藏起视频画面、不阻止熄屏，持部分唤醒锁（`PARTIAL_WAKE_LOCK`）保证熄屏后继续解码，`onPause` 也不暂停；屏幕上换成大字时间 + 标题。
- **系统解码兜底**：ijk 解不开（缺 TLS、403、容器不支持）时自动切到 framework 的 `MediaPlayer`，不直接报"无法播放"。
- **代理拉流**：传 `EXTRA_PROXY="host:port"` 时通过 ijk 的 `http_proxy` 走 HTTP 代理，https 目标自动 CONNECT。
- **播放器设置（PlayerPrefs）**：解码方式（硬解 / 软解）、显示方式（自动 / Texture / Surface）、音频 OpenSL ES、长按倍速、视频可缩放、缩放时可移动、循环、熄屏继续播放、默认听视频——键名沿用哔哩终端 `player_*`，由宿主设置页写入，库内只读。
- **五语种**：简体中文 / 繁體中文 / English / Español / Русский。

---

## 📦 接入

```groovy
// settings.gradle
include ':player'
include ':ijkplayer-java'   // ijk 的 Java 层，随仓库一起分发

// app/build.gradle
dependencies {
    implementation project(':player')   // :player 内部 api 依赖 :ijkplayer-java
}
```

原生库只在 `player/src/main/jniLibs/armeabi-v7a/`（`libijkplayer.so`、`libijkffmpeg.so`、`libijksdl.so`）。**没有 `arm64-v8a`**：BiliClient 仓库本身也只带 armeabi-v7a，纯 64 位设备需自行补编译一份 ijk。

```java
Intent intent = new Intent(context, io.github.gohoski.watchplayer.PlayerActivity.class);
intent.putExtra(PlayerActivity.EXTRA_URL, playableUrl);       // http(s) / 本地路径
intent.putExtra(PlayerActivity.EXTRA_POSITION, positionMs);   // 可选，从哪里接着放
intent.putExtra(PlayerActivity.EXTRA_TITLE, title);           // 可选，顶部标题
startActivityForResult(intent, REQUEST_PLAYER);

// onActivityResult
int position = PlayerActivity.readPosition(data);             // 没拿到返回 -1
```

网络流需要宿主自己声明 `INTERNET` 权限；HTTP 流的 `Referer` 已在本库内部带上。

---

## 🔌 公开 API

| 名字 | 类型 | 说明 |
| --- | --- | --- |
| `PlayerActivity.EXTRA_URL` | String | 要播的地址，必填 |
| `PlayerActivity.EXTRA_TITLE` | String | 顶部标题，可选 |
| `PlayerActivity.EXTRA_ID` | String | 业务 id，可选，本页只透传不解析 |
| `PlayerActivity.EXTRA_POSITION` | int | 起始毫秒，默认 0（> 5 秒才会真的 seek 并提示续播） |
| `PlayerActivity.RESULT_POSITION` | int | 结果里的退出进度 |
| `PlayerActivity.readPosition(Intent)` | static int | 读进度，没数据返回 -1 |

---

## 🧱 目录

```
player/src/main/java/io/github/gohoski/watchplayer/
├── PlayerActivity.java            播放页：ijk 接法、surface/texture、圆屏尺寸、手势、表冠、控制层
├── ScaleGestureDetector.java      双指缩放识别（取自 BiliClient，AOSP 派生实现）
├── ViewScaleGestureListener.java  缩放落到 View 上，1×–5×
└── PlayerIcons.java               播放 / 暂停 / 关闭图标（Path 现画）

ijkplayer-java/                          ijk 内核 Java 层（取自 BiliClient 内置模块）
player/src/main/jniLibs/armeabi-v7a/     ijk 原生库
player/src/main/res/layout/watch_player.xml   从 activity_player.xml 裁剪
```

---

## 🛠 构建

```bash
export ANDROID_HOME=/path/to/android-sdk
./gradlew :player:assembleDebug
```

产物：`player/build/outputs/aar/player-debug.aar`（约 2.4MB，含三个 `.so`）。

> 已知坑：`assembleRelease` 与 `assembleDebug` 别塞进同一次 Gradle 调用，增量打包会产出体积异常的结果；分开跑。

---

## 📄 许可

[GNU GPL v3.0](LICENSE)。来源与第三方声明见 [NOTICE.md](NOTICE.md) 与 [docs/ATTRIBUTION.md](docs/ATTRIBUTION.md)。
