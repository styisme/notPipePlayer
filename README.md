**简体中文** | [English](README_EN.md)

# notPipePlayer

> notPipe 手表版用的全屏播放页。**零依赖 Android library**：只用系统 framework（`VideoView` / `MediaPlayer`），不引 AppCompat、不引 Media3，`minSdk 14` 也能跑。

[![Version](https://img.shields.io/badge/version-0.1.0-512BD4)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Min SDK](https://img.shields.io/badge/minSdk-14-brightgreen)]()
[![Made with AI](https://img.shields.io/badge/made%20with-AI-FF6B6B)](docs/AI_DISCLOSURE.md)

---

## 为什么单独开一个仓库

主工程 [notPipeWatch](https://github.com/styisme/notPipeWatch) 是 MIT。播放器想按哔哩终端（BiliClient，GPL-3.0）在手表上的观感来做，但**GPL 代码不能"搬个地方就洗白"**：把 GPL 源码放进另一个仓库，那个仓库自己就是 GPL；主工程链接它之后整体仍须按 GPL 分发。

所以这里的做法是：**按那套交互自己写一份实现，仓库用 MIT**。这样主工程能保持 MIT，播放器也能单独迭代、单独被别的项目用。

👉 边界写得比较细：见 [docs/ATTRIBUTION.md](docs/ATTRIBUTION.md)。

---

## ✨ 这个播放页做了什么

- **一进来就放**：传 URL 立刻起播，不需要外面再塞 `MediaController`。
- **退出带回进度**：关掉播放页时把当前毫秒数放在结果里，下次从那里接着放。
- **表冠**：转动 = 前后 5 秒；表冠主键（`KEYCODE 285`）、返回键、菜单键都退出播放。
- **手势**：单击显隐控制条（播放中 3.5 秒自动隐藏）/ 双击播放暂停 / 左右拖动 ±120 秒快进快退 / 长按临时 2×。
- **倍速**：0.5×、0.75×、1×、1.25×、1.5×、2×（API 23+ 才有，低版本自动隐藏入口）。
- **全屏**：`Theme.NoTitleBar.Fullscreen` + 沉浸式系统栏，屏幕常亮。
- **零资源依赖**：图标用 `Path` 现画（`PlayerIcons`），不依赖 `VectorDrawable`（那要 API 21+）。
- **五语种**：简体中文 / 繁體中文 / English / Español / Русский。

---

## 📦 接入

### 1. 加模块

把 `player/` 目录拷进你的工程（或者 `git submodule add`），然后：

```groovy
// settings.gradle
include ':player'

// app/build.gradle
dependencies {
    implementation project(':player')
}
```

不需要任何额外依赖。库自己的 `compileSdk 33 / minSdk 14 / targetSdk 26` 会跟着你的工程走。

### 2. 调起播放页

```java
Intent intent = new Intent(context, io.github.gohoski.watchplayer.PlayerActivity.class);
intent.putExtra(PlayerActivity.EXTRA_URL, playableUrl);       // http(s) / content / file
intent.putExtra(PlayerActivity.EXTRA_POSITION, positionMs);   // 可选，从哪里接着放
intent.putExtra(PlayerActivity.EXTRA_TITLE, title);           // 可选，目前只透传
startActivityForResult(intent, REQUEST_PLAYER);
```

### 3. 收回进度

```java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    if (requestCode == REQUEST_PLAYER) {
        int position = PlayerActivity.readPosition(data); // 没拿到返回 -1
        if (position >= 0) resumeFrom = position;
    }
}
```

### 4. 清单

不用改。库的 `AndroidManifest.xml` 里已经声明了 `PlayerActivity`（`exported="false"`、`singleTop`、自带全屏主题），合并进你的 APK 即可。

---

## 🔌 公开 API

| 名字 | 类型 | 说明 |
| --- | --- | --- |
| `PlayerActivity.EXTRA_URL` | String | 要播的地址，必填 |
| `PlayerActivity.EXTRA_TITLE` | String | 标题，可选 |
| `PlayerActivity.EXTRA_ID` | String | 业务 id，可选，仅透传 |
| `PlayerActivity.EXTRA_POSITION` | int | 起始毫秒，默认 0 |
| `PlayerActivity.RESULT_POSITION` | int | 结果里的退出进度 |
| `PlayerActivity.readPosition(Intent)` | static int | 读进度，没数据返回 -1 |

`PlayerControls` 是公用的控制层，宿主也可以自己 new 一个塞进 `FrameLayout`——它就吃一个 `VideoView`，`onPrepared(MediaPlayer)` 时把 player 交进去即可（倍速要用）。

---

## 🧱 目录

```
player/src/main/java/io/github/gohoski/watchplayer/
├── PlayerActivity.java   全屏播放页：起播、表冠、按键、结果回传
├── PlayerControls.java   自绘控制层：进度条、播放暂停、倍速、手势
├── PlayerIcons.java      Path 现画的播放/暂停/关闭图标
└── PlaybackSpeed.java    倍速兼容层（隔离 API 23 的 PlaybackParams）
```

---

## 🛠 构建

```bash
export ANDROID_HOME=/path/to/android-sdk
./gradlew :player:assembleDebug
```

产物：`player/build/outputs/aar/player-debug.aar`。

> 已知坑：`assembleRelease` 与 `assembleDebug` 别塞进同一次 Gradle 调用，增量打包会产出体积异常的包；分开跑。

---

## 📄 许可

[MIT](LICENSE)。第三方与来源边界见 [NOTICE.md](NOTICE.md) 与 [docs/ATTRIBUTION.md](docs/ATTRIBUTION.md)。
