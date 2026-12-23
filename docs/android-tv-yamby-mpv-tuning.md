# Android TV / Sony BRAVIA / NVIDIA Shield TV 4K Emby Tuning Guide (2026): Yamby & AfuseKt MPV Setup

> Practical living-room setup notes for **Sony BRAVIA (Google TV)**, **NVIDIA Shield TV Pro**, and **Android TV boxes** streaming 4K HDR10, Dolby Vision, and styled ASS/SSA bilingual subtitles via **Yamby** and **AfuseKt**.

完整图文实测与多语配置手册：[Android TV / Sony BRAVIA / Shield TV 4K Emby 指南](https://embys.cc/en/guides/android-tv-yamby-afusekt-4k-cinema-guide/) · [中文版指南](https://embys.cc/zh/guides/android-tv-yamby-afusekt-4k-cinema-guide/) · [全平台客户端文档](https://embys.cc/zh/docs/clients/)。

---

## 1. Why Switch to MPV Core on Android TV?

Default ExoPlayer / Media3 playback on many smart TVs struggles with two common 4K home-cinema edge cases:
1. **Complex ASS / SSA styled subtitles** (anime & bilingual dual-track subtitles): ExoPlayer frequently strips styling, misplaces top/bottom tracks, or triggers unnecessary server-side subtitle burn-in transcoding.
2. **High-bitrate 4K HEVC 10-bit remux seeking**: Hardware-accelerated **MPV** handles rapid timeline scrubbing and multi-track audio switching with significantly lower frame-drop rates.

| Client | Best Hardware | Recommended Core | Key Strengths |
| :--- | :--- | :--- | :--- |
| **Yamby** | Android TV / Sony BRAVIA / Shield TV / Android Tablets | **MPV** (`hwdec=mediacodec-copy` or `mediacodec`) | Ultra-fast library navigation, native `libass` ASS/SSA rendering, `.strm` direct play |
| **AfuseKt** | Google TV / Android TV boxes | **MPV / ExoPlayer** (auto fallback) | Clean D-pad remote focus navigation, intuitive poster-wall layout for family members |

---

## 2. Recommended MPV & Hardware Settings (Sony BRAVIA / Shield TV)

1. **Decoder**: Enable **Hardware Decoding** (`MediaCodec`). If you notice green flicker on certain 10-bit profiles on older MediaTek TV SoCs, switch from `mediacodec` to `mediacodec-copy`.
2. **Audio Passthrough (eARC)**: Set Android TV system **Digital Audio Out** to `Pass through` (not `Auto` PCM) and enable Passthrough in Yamby/AfuseKt so Dolby Atmos (EAC3 / TrueHD on Shield TV) and DTS-HD reach your soundbar/AVR untouched.
3. **Frame Rate Matching**: Enable Android TV / Shield **Match Content Frame Rate** (`Seamless` or `Non-seamless`) to avoid 24p cinema judder on 60Hz panels.
4. **Network Bottleneck Warning (100Mbps RJ45 Trap)**: Most Sony BRAVIA, LG, and TCL 4K TVs still ship with a **100Mbps wired Ethernet port**, which chokes on 85–110Mbps 4K HDR remux spikes. Use **5GHz Wi-Fi 6** (300–600Mbps real throughput) or a **USB 3.0 Gigabit Ethernet adapter** (Realtek RTL8153) plugged into the TV's blue USB 3.0 port.

---

## 3. Quick Troubleshooting Links

- [Emby 403 / 404 & 4K Buffering Troubleshooting Reference](https://embys.cc/zh/docs/troubleshooting/)
- [All-Platform Emby Client Downloads & Setup](https://embys.cc/en/docs/clients/)
- [Apple TV 4K Player Benchmark: Infuse Pro vs. SenPlayer vs. Forward](./apple-tv-4k-player-benchmark-2026.md)
- [HKAIEmby 4K Home Cinema Portal](https://embys.cc/en/)
