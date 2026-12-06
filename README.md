# 🏮 Lantern Hunt (Fener Avı)

A fast-paced HTML5 reflexes game built for [YouTube Playables](https://www.youtube.com/playables). Tap glowing lanterns before they fade — but watch out for bombs!

🎮 **[Play Now](https://serhatturkmen.github.io/fener-avi/)**

<p align="center">
  <img src="screenshots/home.png" width="250" alt="Home Screen" />
  <img src="screenshots/gameplay.png" width="250" alt="Gameplay" />
</p>

## Features

- **50 levels** with progressive difficulty — lanterns fade faster, spawn quicker
- **7 unlockable skins** — Classic, Ice, Rose, Star, Heart, Diamond, Rainbow
- **Bombs** appear from level 15 — don't tap them! 3 lives per level
- **Gold lanterns** — bonus +3 seconds when caught
- **Combo system** — streak multiplier (x2, x3, x4, x5) every 5 catches
- **Endless mode** — completed all 50 levels? Keep going!
- **Sound effects** — procedural audio via Web Audio API (no files needed)
- **Cloud save** — progress saves via YouTube Playables SDK or localStorage
- **Rewarded ads** — opt-in ad at game over for +10 seconds
- **Bilingual** — full English and Turkish (TR/EN) support
- **Responsive** — works on all aspect ratios (9:32 to 32:9)
- **Tiny bundle** — single HTML file, ~25 KB zipped

## How to Play

1. **Tap lanterns** before they fade out
2. **Catch the goal** number of lanterns before time runs out
3. **Gold lanterns** give +3 seconds — prioritize them!
4. **Avoid bombs** (level 15+) — tapping one costs a life
5. **Build streaks** — consecutive catches multiply your score
6. **Unlock skins** — new lantern styles at levels 5, 10, 15, 25, 35, 50

## Tech Stack

- Pure **HTML5 Canvas** — no frameworks, no dependencies
- **Web Audio API** — procedural sound effects (oscillator-based)
- **YouTube Playables SDK** — cloud save, ads, pause/resume, score reporting
- Single self-contained HTML file
- ES5 compatible (no transpilation needed)

## Project Structure

```
├── index.html              # Web version (playable standalone)
├── fener-avi-playables/
│   └── index.html          # YouTube Playables SDK version (source of truth)
├── build.sh                # Generates web version + ZIP from Playables source
├── screenshots/
│   ├── home.png
│   └── gameplay.png
├── LICENSE
└── README.md
```

## Build

The Playables version (`fener-avi-playables/index.html`) is the single source of truth. The web version is derived by stripping the SDK script tag:

```bash
./build.sh
```

This generates:
- `index.html` — web version (for GitHub Pages / standalone play)
- `fener-avi-playables.zip` — Playables bundle (for YouTube Developer Portal)

## YouTube Playables SDK Integration

The game fully implements the YouTube Playables SDK:

| Feature | Implementation |
|---------|---------------|
| `firstFrameReady()` | Called on first animation frame |
| `gameReady()` | Called after save data loads (5s timeout fallback) |
| `loadData()` / `saveData()` | Cloud save with localStorage fallback |
| `sendScore()` | Reports best score |
| `requestInterstitialAd()` | Between levels (90s cooldown) |
| `requestRewardedAd()` | Opt-in at game over for +10s |
| `onPause()` / `onResume()` | System pause/resume handling |
| `isAudioEnabled()` | Respects platform audio toggle |
| `getLanguage()` | TR/EN language detection |

## License

[MIT](LICENSE)

## Author

**Serhat Türkmen** — [GitHub](https://github.com/serhatturkmen) · [LinkedIn](https://www.linkedin.com/in/m-serhat-turkmen/)
