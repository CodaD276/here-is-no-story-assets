# here-is-no-story-assets

**简体中文** | [English](README.en.md)

> 《这里没有故事》（SillyTavern 角色卡）的**音乐资产仓**。
> 卡本身不带这些文件——它按版本标签从这里取，取不到就安静地玩。

![Version](https://img.shields.io/badge/%E8%B5%84%E4%BA%A7-v1-4a6b8a) ![Codec](https://img.shields.io/badge/codec-Opus_96k-8b6f47) ![License](https://img.shields.io/badge/license-CC_BY--NC--SA_4.0-6b4a8a)

## 🎵 曲目

分两层存放，规矩不同：

- **`bgm/` 背景音乐**——长文件，**只在云端**。取不到就安静地玩，不影响任何进度。
- **`sfx/` 音效**——短文件，云端一份、**卡里另有一份**当断网兜底。定典的钟声、
  掷骰的那一下，没网也得响。

| 文件 | 曲名 | 用在哪 | 时长 |
|---|---|---|---|
| `bgm/seamonster.opus` | 海怪 | 梦中梦 · 八音盒（播一次，不循环） | 2:42 |
| `bgm/binding.opus` | 装订之夜 | 终章 | 2:30 |
| `bgm/forge.opus` | 共创 | 开局 · 叙事学家对话 | 2:06 |
| `bgm/map.opus` | 舆图 | 主图漫游 · 基底 | 1:48 |
| `bgm/day.opus` | 昼循环 | 骑士岛 · 白天 | 1:43 |
| `bgm/night.opus` | 夜循环 | 骑士岛 · 夜里 | 1:17 |
| `sfx/seacall.opus` | 海鸣 | 骑士岛 · 海的声音 | 0:18 |
| `sfx/defocus.opus` | 失焦 | 收束 · 主线催逼 | 0:12 |
| `sfx/pending.opus` | 悬稿 | 判定时刻 · 掷骰剧场 | 0:11 |
| `sfx/bell.opus` | 钟鼓 | 定典时刻 | 0:08 |

全部 **Opus 96k VBR · 48kHz 立体声**，母带直编。背景音乐 9.9 MB ＋ 音效 0.6 MB。
卡内另带一份 48k 的音效（约 300 KB）作兜底。
`manifest.json` 里有逐件 sha256 与时长。

## 🔗 怎么取

卡按**版本标签**钉死拉取——老卡永远拉到它出厂时的那一版音乐。

| 路 | 地址 | 建议 |
|---|---|---|
| 镜像 | `https://testingcf.jsdelivr.net/gh/CodaD276/here-is-no-story-assets@v1/sfx/bell.opus` | 🇨🇳 国内推荐 |
| 镜像（备） | `https://cdn.jsdelivr.net/gh/CodaD276/here-is-no-story-assets@v1/sfx/bell.opus` | 🌏 通用 |
| 原站 | `https://raw.githubusercontent.com/CodaD276/here-is-no-story-assets/v1/sfx/bell.opus` | 🌏 海外推荐 |

三条源都带 `Access-Control-Allow-Origin: *`，浏览器可直接取来解码。
卡内自检会实测这几条，**通过哪条就钉哪条**，运行时不偷偷换源。

## 📦 为什么音乐不进卡

角色卡是一张 PNG，文本塞进去要编码转换，**体积会膨胀到 2.67 倍**。
10.5 MB 的音乐塞进去，卡会从 7 MB 涨到 35 MB——导入慢、分享难，
酒馆每次启动还要全量解析。放这儿则一次下载、浏览器缓存，卡一个字节不涨。

## 🎚 母带不在这里

仓里只有成品。母带（WAV，141 MB）留在作者本地——将来要换码率时从母带重出，
不从成品再压（那是二次有损）。

## ⚖️ 许可

**CC BY-NC-SA 4.0**：署名 **魚骨**，禁止任何商业用途，二次创作须以同一协议共享。
详见 [LICENSE.md](LICENSE.md)。
