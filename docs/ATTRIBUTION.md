# 来源与许可边界

## 一句话

交互照哔哩终端的手表播放器**学**，代码是**自己写的**，所以本仓库能按 MIT 发布。

## 为什么不能"复制过去换个仓库"

GPL-3.0 的传染性跟着**代码**走，不跟着仓库走：

- 把 GPL 源码拷进新仓库 → 新仓库里含 GPL 代码 → 整个仓库必须按 GPL-3.0 分发，MIT 声明无效。
- 主工程再链接这个库 → 主工程整体成为 GPL 衍生作品 → 主工程也不能继续标 MIT。

也就是说，"开个新仓库放复制过来的 GPL 播放器"并不能把主工程从 GPL 里摘出来，反而把新仓库也赔进去。

## 实际做法

| 层面 | 来源 | 说明 |
| --- | --- | --- |
| 交互形态（单击显隐、双击暂停、左右拖动 seek、长按 2×、表冠 ±5 秒、倍速档位） | 观察 [BiliClient](https://github.com/huanli233/BiliClient) 在手表上的表现后自行设计 | 功能点本身不受版权保护 |
| 全部 Java 源码（`PlayerActivity` / `PlayerControls` / `PlayerIcons` / `PlaybackSpeed`） | 本仓库自行编写 | 无一行来自 BiliClient |
| 布局 | 没有 XML 布局，控件在代码里拼 | 因此也不存在"抄布局文件"的问题 |
| 图标 | `Path` 现画 | 不引 drawable，也不存在抄资源 |
| 字符串 | 自行撰写，五语种 | — |

## 与 notPipeWatch 的关系

- 主工程 `notPipeWatch` 是 MIT，通过 `implementation project(':player')` 使用本库；本库同为 MIT，不改变主工程的许可。
- 主工程里的业务层仍来自 [gohoski/notPipe](https://github.com/gohoski/notPipe)（WTFPL v2），那部分与本仓库无关，声明在主工程的 `NOTICE.md`。

## 如果你要在此基础上再改

MIT 允许商用、闭源、改名分发，只需保留版权声明与许可文本。请不要把本仓库的 MIT 声明套到别的 GPL 代码上——那样声明本身就不成立。
