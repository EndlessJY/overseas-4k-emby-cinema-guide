# 🎬 Overseas 4K Home Cinema & Emby Client Guide (2026) · 海外华人 4K 家庭影院与 Emby 播放器调优指南

> A practical bilingual reference for overseas households and home-cinema enthusiasts using **Apple TV 4K**, **Infuse Pro**, **SenPlayer**, **Forward**, **AfuseKt**, **Yamby**, and **Google TV / Sony BRAVIA** to configure native 4K Dolby Vision & Dolby Atmos playback.
>
> 面向北美、欧洲、澳洲、日韩与新加坡海外家庭的客厅 4K 影音实测笔记、播放器对比与排错参考。

🌐 **Full 4-Language Interactive Guides & Documentation**: [HKAIEmby (简体中文)](https://embys.cc/zh/) | [English](https://embys.cc/en/) | [繁體中文](https://embys.cc/zh-tw/) | [日本語](https://embys.cc/ja/)

---

## 📚 Repository Deep-Dive Guides (2026)

- 🎛️ **[Apple TV 4K Emby Client Benchmark (2026)](./docs/apple-tv-4k-player-benchmark-2026.md)** — Cold start, Dolby Vision Profile 5/8, eARC Atmos, and ASS subtitles across Infuse Pro Direct Mode, SenPlayer, and Forward.
- 🛠️ **[Emby 403 / 404 & 4K Buffering Troubleshooting Checklist](./docs/emby-403-404-troubleshooting.md)** — Fixing HTTP 403/404, 100Mbps smart TV Ethernet bottlenecks, and router split-routing.
- 📺 **[Android TV / Sony BRAVIA / Shield TV MPV Tuning Guide (2026)](./docs/android-tv-yamby-mpv-tuning.md)** — Yamby & AfuseKt MPV hardware decoding, `libass` ASS subtitles, eARC passthrough, and 100Mbps TV Ethernet fixes.
- 🎥 **[Dolby Vision Profile 5/7/8 & HDMI 2.1 eARC Checklist (2026)](./docs/dolby-vision-profile5-8-earc-checklist.md)** — Avoiding washed-out DV menus, eARC Atmos passthrough, and 100Mbps Ethernet bottlenecks.

---

## 📺 Recommended Client Matrix by Device (2026)

| Platform | Top Pick | Best Alternative | Key Tuning Tip |
| :--- | :--- | :--- | :--- |
| **Apple TV 4K (tvOS)** | **Infuse Pro** (Direct Mode) | **SenPlayer** / **Forward** | Enable *Direct Mode* (no local metadata indexing) + *Match Dynamic Range & Frame Rate* |
| **iPhone / iPad / Mac** | **SenPlayer** | **Infuse Pro** / **Forward** | Fast startup & responsive timeline scrubbing with native ASS/SSA subtitle rendering |
| **Android TV / Sony BRAVIA / Shield** | **Yamby** | **AfuseKt** | Switch playback core to **MPV** + enable Hardware Decoding + Audio Passthrough |
| **Windows / macOS Desktop** | **SenPlayer / Emby Theater** | **Hills / Yamby** | Use native hardware decoding for 4K HDR10 / Dolby Vision tone-mapping |

- 📖 **Full Official Client Setup & Download Index**: [All-Platform Emby Client Guide](https://embys.cc/zh/docs/clients/) ([English Docs](https://embys.cc/en/docs/clients/))
- ⚡ **Infuse Pro Direct Mode Walkthrough**: [Infuse Pro Direct Mode Setup & Dolby Vision Tips](https://embys.cc/zh/guides/infuse-pro-direct-mode-setup-and-sources/)

---

## 🧭 Curated Technical Guides on embys.cc

- 🎛️ [SenPlayer vs. Infuse Pro vs. Forward: Startup Speed, Dolby Vision & Subtitles](https://embys.cc/en/guides/senplayer-vs-infuse-vs-forward-comparison/)
- ⚖️ [Home Cinema Cost & UX Comparison: Self-Hosted NAS vs. Cloud 4K Emby](https://embys.cc/en/guides/nas-vs-cloud-emby-home-cinema/) · [中文版](https://embys.cc/zh/guides/nas-vs-cloud-emby-home-cinema/)
- 🧭 [Overseas 4K Chinese Emby Selection Checklist (2026)](https://embys.cc/en/guides/best-chinese-emby-server-overseas-2026/) · [中文版](https://embys.cc/zh/guides/best-chinese-emby-server-overseas-2026/)
- 📺 [Android TV / Sony BRAVIA / Shield TV 4K Cinema Guide (Yamby & AfuseKt MPV Tuning)](https://embys.cc/en/guides/android-tv-yamby-afusekt-4k-cinema-guide/)
- 🛠️ [Emby 403 / 404 & Network Troubleshooting Reference](https://embys.cc/zh/docs/troubleshooting/)

---

## ✅ Quick 4K HDR / Dolby Vision Checklist

1. **Network**: Use 5GHz Wi-Fi or Gigabit Ethernet. *(Many smart TVs ship with a 100Mbps RJ45 port — 5GHz Wi-Fi or a USB 3.0 Gigabit adapter often delivers much higher sustained bitrate for 4K HDR.)*
2. **Apple TV Video Settings**: Set Format to `4K SDR (60Hz)` and turn ON both **Match Dynamic Range** and **Match Frame Rate** so Dolby Vision / HDR10 triggers natively without UI washout.
3. **Infuse Pro Mode**: Always choose **Direct Mode** instead of Library Mode when connecting to large Emby libraries to avoid slow local metadata syncing.
4. **Audio Passthrough**: For eARC soundbars / AV receivers, set TV Digital Audio Output to **Passthrough** to preserve Dolby Atmos / DTS-HD.

For ongoing 4-language documentation, client benchmarks, and troubleshooting updates, visit **[HKAIEmby Official Guides (embys.cc)](https://embys.cc/zh/)** · [About](https://embys.cc/en/about/).
