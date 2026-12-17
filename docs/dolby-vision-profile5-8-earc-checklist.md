# 🎥 Dolby Vision Profile 5/7/8 & HDMI 2.1 eARC Living-Room Checklist (2026)

> A practical engineering reference for **Apple TV 4K (tvOS)**, **Sony BRAVIA / Google TV**, and **NVIDIA Shield TV** households playing high-bitrate 4K HDR10 / Dolby Vision & Dolby Atmos streams over **Emby** without washed-out menus, green/purple color shifts, or audio drops.
>
> Full interactive guides & 4-language client documentation: [HKAIEmby English Portal](https://embys.cc/en/) · [Troubleshooting Reference](https://embys.cc/en/docs/troubleshooting/)

---

## 1. Dolby Vision Profile Compatibility Matrix (2026)

Understanding which Dolby Vision profile a file uses prevents 90% of "purple/green tint" and fallback-to-SDR complaints:

| DV Profile | Typical Source | Fallback Base Layer | Apple TV 4K (Infuse Pro / SenPlayer) | Android TV / Shield TV (Yamby MPV / AfuseKt) |
| :--- | :--- | :--- | :--- | :--- |
| **Profile 5 (P5)** | Streaming WEB-DL | None (IPT-PQ-C2) | Native DV output (accurate colors on tvOS) | Requires DV-capable TV/SoC; falls back to tone-mapping on SDR displays |
| **Profile 8.1 (P8.1)** | Remux / hybrid encodes | HDR10 base layer | Native DV on Infuse Pro Direct Mode & SenPlayer | Native DV passthrough on Shield TV Pro / Sony BRAVIA |
| **Profile 7 (MEL/FEL)** | UHD Blu-ray Remux | HDR10 base layer | Converted to P8.1 (MEL) on tvOS; FEL enhancement layer ignored by Apple hardware | Shield TV Pro plays MEL; full dual-layer FEL requires dedicated CoreELEC boxes |

- Deep player comparison (startup latency, DV P5/P8 handling, and styled ASS subtitles): [SenPlayer vs. Infuse Pro vs. Forward Full Comparison](https://embys.cc/en/guides/senplayer-vs-infuse-vs-forward-comparison/)

---

## 2. Apple TV 4K Display & Match Settings (Eliminating Washed-Out UI)

Do **not** force Apple TV 4K to `4K Dolby Vision` globally. Forcing DV makes tvOS menus and SDR content look overly bright or desaturated and breaks 23.976fps cadence.

1. **Format**: Set to `4K SDR (60Hz)` (`4:4:4` if HDMI bandwidth allows, otherwise `4:2:0`).
2. **Match Content**: Enable **both** `Match Dynamic Range = ON` and `Match Frame Rate = ON`.
3. **HDMI Output**: `YCbCr` (or `RGB High` only if you observe raised black levels on specific OLED panels).
4. **Infuse Pro Connection**: Always connect large Emby libraries via **Direct Mode** (`Infuse 7.7+`) instead of Library Mode so browsing starts in ~2 seconds with zero local iCloud metadata bloat. See [Infuse Pro Direct Mode Setup Guide](https://embys.cc/zh/guides/infuse-pro-direct-mode-setup-and-sources/).

---

## 3. HDMI 2.1 eARC & Dolby Atmos Passthrough Checklist

When audio drops out or downmixes to stereo PCM 2.0 on a soundbar or AVR:

- **Physical topology**: For full TrueHD Atmos / DTS-HD MA passthrough on Android TV / Shield TV, connect the player directly to an **HDMI-In port on the AVR/soundbar**, or verify the TV supports **eARC (not legacy ARC)** with `Digital Audio Output = Passthrough` (never `PCM` or `Auto-reencode`).
- **Apple TV 4K audio reality**: tvOS decodes multichannel audio internally to **LPCM 5.1/7.1** and carries **Dolby MAT 2.0** for Atmos—this is lossless and expected behavior on Apple TV, not a downgrade.
- **Subtitle burn-in trap**: Never let the server transcode 4K HDR solely to burn in styled `.ass`/`.ssa` subtitles. Use **SenPlayer** (Apple) or **Yamby (MPV core) / AfuseKt** (Android TV) for native client-side `libass` rendering.

---

## 4. Network Throughput & 100Mbps TV Ethernet Bottleneck

Peak bitrates on 4K UHD Remux streams routinely burst past **110–135 Mbps**. Many modern 4K OLED TVs still ship with a **100Mbps Fast Ethernet (RJ45)** port:

1. If playback buffers during high-motion HDR scenes on wired Ethernet, switch the TV to **5GHz Wi-Fi 6** (real-world 300–600 Mbps) or attach a **USB 3.0 Gigabit Ethernet adapter**.
2. Disable redundant local VPN/proxy split-routing on overseas direct routes to avoid elevated RTT or HTTP `403/404` handshake failures.

---

## Related Living-Room References

- 🧭 [Best Chinese Emby Server Abroad (2026 Buyer & Line Checklist)](https://embys.cc/en/guides/best-chinese-emby-server-overseas-2026/)
- 🛠️ [Emby 403 / 404 & 4K Buffering Troubleshooting Docs](https://embys.cc/en/docs/troubleshooting/)
- 📖 [All-Platform Emby Client Setup Index](https://embys.cc/en/docs/clients/)
- 🎬 [HKAIEmby 4K Home Cinema Portal](https://embys.cc/en/)
