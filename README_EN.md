[简体中文](README.md) | **English**

# notPipePlayer

> A full-screen watch video player page used by the notPipe watch build. **Zero-dependency Android library**: plain framework classes only (`VideoView` / `MediaPlayer`) — no AppCompat, no Media3, works down to `minSdk 14`.

---

## Why a separate repo

The main app [notPipeWatch](https://github.com/styisme/notPipeWatch) is MIT licensed. The player aims for the same watch feel as BiliClient (GPL-3.0), but **moving GPL code into another repository does not launder the license**: that repository itself becomes GPL, and anything linking it must ship under GPL too.

So this repo contains an **independent implementation** of that interaction model and is licensed MIT. The main app stays MIT, and the player can be versioned and reused on its own.

See [docs/ATTRIBUTION.md](docs/ATTRIBUTION.md) for the exact boundary.

---

## Features

- **Plays immediately** — hand it a URL; no external `MediaController` needed.
- **Resume on return** — the exit position (ms) comes back in the activity result.
- **Crown** — rotate to seek ±5 s; crown key (`KEYCODE 285`), back and menu keys exit.
- **Gestures** — tap to toggle controls (auto-hide after 3.5 s while playing), double-tap play/pause, horizontal drag to seek ±120 s, long-press for temporary 2×.
- **Speed** — 0.5× / 0.75× / 1× / 1.25× / 1.5× / 2× (API 23+; the entry hides itself on older devices).
- **Full screen** — fullscreen theme, immersive system bars, screen kept awake.
- **No drawable assets** — icons are drawn with `Path` (`PlayerIcons`), so no `VectorDrawable` (API 21+) requirement.
- **Five locales** — zh-CN, zh-TW, en, es, ru.

---

## Usage

```groovy
// settings.gradle
include ':player'
// app/build.gradle
dependencies { implementation project(':player') }
```

```java
Intent intent = new Intent(context, io.github.gohoski.watchplayer.PlayerActivity.class);
intent.putExtra(PlayerActivity.EXTRA_URL, playableUrl);
intent.putExtra(PlayerActivity.EXTRA_POSITION, positionMs); // optional
startActivityForResult(intent, REQUEST_PLAYER);

// onActivityResult
int position = PlayerActivity.readPosition(data); // -1 when absent
```

`PlayerActivity` is already declared in the library manifest (`exported="false"`, `singleTop`, fullscreen theme), so no manifest edits are required.

### Public API

| Name | Type | Notes |
| --- | --- | --- |
| `PlayerActivity.EXTRA_URL` | String | Media URL, required |
| `PlayerActivity.EXTRA_TITLE` | String | Optional |
| `PlayerActivity.EXTRA_ID` | String | Optional passthrough |
| `PlayerActivity.EXTRA_POSITION` | int | Start position in ms |
| `PlayerActivity.RESULT_POSITION` | int | Exit position in ms |
| `PlayerActivity.readPosition(Intent)` | static int | Reads it, `-1` if missing |

---

## Build

```bash
export ANDROID_HOME=/path/to/android-sdk
./gradlew :player:assembleDebug
```

> Known trap: do not run `assembleRelease` and `assembleDebug` in a single Gradle invocation — incremental packaging can emit a mis-sized APK. Run them separately.

---

## License

[MIT](LICENSE). Third-party notices in [NOTICE.md](NOTICE.md).
