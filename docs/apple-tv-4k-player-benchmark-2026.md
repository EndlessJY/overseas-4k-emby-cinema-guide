# Apple TV 4K Emby Client Benchmark (2026): Infuse Pro Direct Mode vs. SenPlayer vs. Forward vs. VidHub

> Practical living-room test notes for 4K HDR10, Dolby Vision (Profile 5 & 8), Dolby Atmos eARC passthrough, and ASS/SSA bilingual subtitles on **Apple TV 4K (2nd & 3rd Gen, tvOS 18+)** and **iOS / macOS**.

For the full interactive comparison charts and multi-language screenshots, see the [SenPlayer vs Infuse Pro vs Forward full comparison](https://embys.cc/en/guides/senplayer-vs-infuse-vs-forward-comparison/) and the [Infuse Pro 直连模式配置教程](https://embys.cc/zh/guides/infuse-pro-direct-mode-setup-and-sources/).

---

## 1. Side-by-Side Living-Room Benchmark (Apple TV 4K)

| Dimension | Infuse Pro (Direct Mode) | SenPlayer | Forward | VidHub |
| :--- | :--- | :--- | :--- | :--- |
| **Cold-Start Library Load (100k+ items)** | ~1.5–2.5s (Direct Mode) | ~1.0–1.5s | ~1.5–2.0s | ~2.0–3.0s |
| **4K Dolby Vision (Profile 5 / 8)** | Reference-grade tone mapping | Excellent (Profile 5/8) | Very Good | Good (watch Profile 5 fallback) |
| **Dolby Atmos / Lossless Audio** | Spatial / LPCM / eARC | Smooth eARC stereo & surround | Solid everyday Atmos/EAC3 | Good everyday EAC3 |
| **ASS / SSA Styled Subtitles** | Good (complex vector effects simplified) | Strong libass rendering | Strong subtitle sync | Good basic ASS/SRT |
| **Best Use Case** | Reference OLED TV + Home Theater | Fast channel-surfing & anime ASS subs | Clean minimalist Apple ecosystem UI | Budget cross-device sync |

---

## 2. Recommended Apple TV 4K Video & Audio Baseline

1. **Video Format**: Set tvOS to `4K SDR (60Hz)` instead of forcing permanent Dolby Vision on menus.
2. **Match Content**: Enable **Match Dynamic Range** and **Match Frame Rate** (`Settings -> Video and Audio -> Match Content`). This prevents washed-out SDR menus while triggering native 24p Dolby Vision / HDR10 on playback.
3. **Infuse Pro Direct Mode**: When adding an Emby media server, disable *Library Mode* and choose **Direct Mode**. Library Mode attempts to index every episode locally and can stall for hours on large libraries; Direct Mode queries the Emby server on demand in under 2 seconds.
4. **Audio Output**: Connect Apple TV 4K directly to an HDMI 2.1 eARC soundbar or AV receiver, and set TV Digital Audio Output to **Passthrough** (avoid TV-side PCM downmixing).

---

## 3. Related Reference Guides

- [HKAIEmby 4K Home Cinema Portal](https://embys.cc/en/) — Overview of multi-region 4K streaming architecture and client recommendations
- [All-Platform Emby Client Setup & Download Index](https://embys.cc/en/docs/clients/) — Apple TV, iOS, Android TV, Sony BRAVIA, Shield TV, macOS, and Windows
- [Android TV / Sony BRAVIA / Shield TV MPV Tuning (Yamby & AfuseKt)](https://embys.cc/en/guides/android-tv-yamby-afusekt-4k-cinema-guide/)
- [Emby 403 / 404 & Playback Troubleshooting Checklist](./emby-403-404-troubleshooting.md)
