# here-is-no-story-assets

[简体中文](README.md) | **English**

> Music assets for ***Here Is No Story*** (《这里没有故事》), a SillyTavern character card.
> The card ships without these files — it fetches them by version tag, and plays silent if it can't.

![Version](https://img.shields.io/badge/assets-v1-4a6b8a) ![Codec](https://img.shields.io/badge/codec-Opus_96k-8b6f47) ![License](https://img.shields.io/badge/license-CC_BY--NC--SA_4.0-6b4a8a)

## 🎵 Tracks

Two tiers, deliberately:

- **`bgm/`** — long background pieces, **cloud only**. If they can't be fetched, the game simply plays silent.
- **`sfx/`** — short cues, hosted here *and* carried inside the card as an offline fallback.
  The canonization bell and the dice-roll sting have to sound even with no network.

Ten pieces, **Opus 96 kbps VBR, 48 kHz stereo**, straight from the WAV masters — 9.9 MB of music plus 0.6 MB of cues.
Per-file SHA-256 and durations live in `manifest.json`.

## 🔗 Fetching

The card pins a **version tag**, so a card always gets the music it shipped with.

```
https://testingcf.jsdelivr.net/gh/CodaD276/here-is-no-story-assets@v1/sfx/bell.opus   # mirror
https://cdn.jsdelivr.net/gh/CodaD276/here-is-no-story-assets@v1/sfx/bell.opus         # mirror
https://raw.githubusercontent.com/CodaD276/here-is-no-story-assets/v1/sfx/bell.opus   # origin
```

All three send `Access-Control-Allow-Origin: *`, so a browser can fetch and decode them directly.
The card's self-check probes them and **pins whichever one answered** — it never switches sources silently.

## 📦 Why the music isn't inside the card

A character card is a PNG; text baked into it inflates **2.67×**. Inlining 10.5 MB of audio
would push the card from 7 MB to 35 MB. Hosted here, it downloads once and the browser caches it.

## ⚖️ License

**CC BY-NC-SA 4.0** — attribution to **魚骨**, strictly non-commercial, share-alike. See [LICENSE.md](LICENSE.md).
