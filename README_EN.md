[简体中文](README.md) | **English**

# notPipePlayer

> Full-screen video player page for the notPipe watch build. The playback core and interaction model are **ported from BiliClient** (`PlayerActivity`), trimmed down for a watch screen and stripped of everything except "play one video".

[![Version](https://img.shields.io/badge/version-0.2.0-512BD4)]()
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Min SDK](https://img.shields.io/badge/minSdk-14-brightgreen)]()

---

## What this is

A port of the player in [BiliClient](https://github.com/huanli233/BiliClient) (GPL-3.0): the ijkplayer setup, the round-screen inscribed-rectangle math in `changeVideoSize`, the pinch/drag gesture handling, the long-press 3×, the 250 ms progress timer and the speed panel all come from its `com.RobinNotBad.BiliClient.activity.player.PlayerActivity`. Danmaku, subtitles, quality, parts, interactive video, live, audio-only and the battery / viewer-count widgets are removed; the controls are rebuilt for a watch.

**This repo is therefore GPL-3.0.** That is the direct consequence of copying GPL code: the license travels with the code, not with the repository. The main app [notPipeWatch](https://github.com/styisme/notPipeWatch) links this library, so it ships under GPL-3.0 as well. Details in [docs/ATTRIBUTION.md](docs/ATTRIBUTION.md).

With gratitude to huanli233, author of BiliClient.

---

## Features

- **ijkplayer core** — the full BiliClient option set (`mediacodec`, `framedrop 4`, `start-on-prepared`, `soundtouch`, `reconnect`, 15 MB buffer, `flush_packets`, …): hardware decoding plus reconnect on stream drop.
- **Surface / texture dual path** — `TextureView` below SDK 26, `SurfaceView` above; both call `prepareAsync()` only once the surface exists (the equivalent of BiliClient's polling timer).
- **Round screens** — `changeVideoSize()` keeps BiliClient's inscribed-rectangle formula
  \(\text{side}=\sqrt{\dfrac{w^2}{h^2/w^2+1}}\), so the corners of the frame never fall outside the bezel; square screens use plain aspect fitting.
- **Gestures** — pinch to zoom 1×–5×, one/two-finger pan with the \(0.5\cdot w\cdot(\text{scale}-1)\) boundary clamp, double-tap to reset zoom or toggle play, long-press for temporary 3×, single tap to toggle the controls (auto-hide after 4 s).
- **Crown** — rotate to seek ±5 s; crown key (`KEYCODE 285`), back and menu keys exit.
- **Controls** — seek bar with `secondaryProgress` buffering, timecode, play/pause, speed panel (0.5×–3.0×, eight steps), loop toggle, volume toast.
- **Resume on return** — the exit position in ms comes back in the activity result.
- **Listen-only mode** — with `EXTRA_AUDIO_ONLY=true` the player keeps audio only: the video surface is hidden, the screen is allowed to turn off, a `PARTIAL_WAKE_LOCK` keeps decoding alive and `onPause` does not pause. The screen shows a large elapsed time and the title.
- **System-decoder fallback** — if ijk cannot open the stream (missing TLS, 403, unsupported container) playback falls back to the framework `MediaPlayer` instead of failing outright.
- **Proxy streaming** — pass `EXTRA_PROXY="host:port"` and the stream is fetched through ijk's `http_proxy`; https targets tunnel via CONNECT.
- **Player preferences (`PlayerPrefs`)** — decoding (hardware / software), surface (auto / Texture / Surface), OpenSL ES audio, long-press speed, pinch to scale, move while scaled, loop, background playback and audio-only default. Keys reuse BiliClient's `player_*` names; the host app writes them, the library only reads.
- **Five locales** — zh-CN, zh-TW, en, es, ru.

---

## Usage

```groovy
// settings.gradle
include ':player'
include ':ijkplayer-java'

// app/build.gradle
dependencies { implementation project(':player') }  // :player api-depends on :ijkplayer-java
```

Native libraries ship only for `armeabi-v7a` (`libijkplayer.so`, `libijkffmpeg.so`, `libijksdl.so`), matching BiliClient's own `libs/` folder — there is **no `arm64-v8a`** build; add one yourself if you target 64-bit-only hardware.

```java
Intent intent = new Intent(context, io.github.gohoski.watchplayer.PlayerActivity.class);
intent.putExtra(PlayerActivity.EXTRA_URL, playableUrl);
intent.putExtra(PlayerActivity.EXTRA_POSITION, positionMs); // optional
startActivityForResult(intent, REQUEST_PLAYER);

// onActivityResult
int position = PlayerActivity.readPosition(data); // -1 when absent
```

The host app must declare `INTERNET` for network streams; the library adds a `Referer` header for HTTP sources.

### Public API

| Name | Type | Notes |
| --- | --- | --- |
| `PlayerActivity.EXTRA_URL` | String | Media URL, required |
| `PlayerActivity.EXTRA_TITLE` | String | Optional top-bar title |
| `PlayerActivity.EXTRA_ID` | String | Optional passthrough |
| `PlayerActivity.EXTRA_POSITION` | int | Start position in ms (> 5 s is actually seeked, with a resume toast) |
| `PlayerActivity.RESULT_POSITION` | int | Exit position in ms |
| `PlayerActivity.readPosition(Intent)` | static int | Reads it, `-1` if missing |

---

## Build

```bash
export ANDROID_HOME=/path/to/android-sdk
./gradlew :player:assembleDebug
```

Output: `player/build/outputs/aar/player-debug.aar` (~2.4 MB including the three `.so` files).

> Known trap: do not run `assembleRelease` and `assembleDebug` in a single Gradle invocation.

---

## License

[GNU GPL v3.0](LICENSE). See [NOTICE.md](NOTICE.md) and [docs/ATTRIBUTION.md](docs/ATTRIBUTION.md).
