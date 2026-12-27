# Apple Vision Pro, MacBook Liquid Retina XDR & OLED TV 4K HDR Cinema Guide (No-NAS Direct Mode & Infuse 403 Fix)

Practical hardware playback and network tuning notes maintained by **[HKAIEmby (`embys.cc`)](https://embys.cc/en/)** for running high-bitrate 4K HDR10 / Dolby Vision home cinema across **Apple Vision Pro (visionOS)**, **MacBook Pro (Liquid Retina XDR)**, and **LG C-Series / Sony BRAVIA OLED TVs** without maintaining a local multi-bay NAS.

- **Full Device & Display Tuning Guide (EN)**: [Apple Vision Pro, MacBook XDR & OLED TV 4K Emby Cinema Guide](https://embys.cc/en/guides/apple-vision-pro-macbook-oled-tv-emby-cinema/)
- **中文多端旗舰屏幕调优指南 (ZH)**: [Apple Vision Pro / MacBook XDR / OLED 电视免 NAS 4K 影院指南](https://embys.cc/zh/guides/apple-vision-pro-macbook-oled-tv-emby-cinema/)
- **Infuse HTTP 403 & Cross-Ocean Buffering Fix (EN)**: [How to Fix Infuse Emby 403 Error & Evening Buffering](https://embys.cc/en/guides/fix-infuse-emby-403-error-buffering-guide/)
- **Infuse 403 报错与跨洋缓冲排障手册 (ZH)**: [Infuse 连接 Emby 报 403 错误与卡顿排障指南](https://embys.cc/zh/guides/fix-infuse-emby-403-error-buffering-guide/)

---

## 1. Display Pipeline & Client Matrix Across Flagship Screens

| Device Class | Recommended Client | Display / Color Pipeline | Critical Playback Setting |
| :--- | :--- | :--- | :--- |
| **Apple Vision Pro (visionOS 2+)** | **Infuse Pro** / **SenPlayer** | Micro-OLED HDR / Cinema Environment | Enable **Direct Mode** + disable background library indexing to prevent thermal throttling during 60–80 Mbps HEVC playback |
| **MacBook Pro 14"/16" (Mini-LED XDR)** | **Infuse Pro (macOS)** / **SenPlayer** | Extended Dynamic Range (EDR 1000–1600 nits) | Keep macOS preset on **Apple XDR Display (P3-1600 nits)**; avoid third-party screen dimming overlays that clamp EDR headroom to SDR |
| **LG OLED (C3/C4/G4) & Sony BRAVIA** | **Apple TV 4K + Infuse Pro** or **Yamby (MPV)** | Dolby Vision Profile 5/8 + HDMI 2.1 eARC | Lock Apple TV to `4K SDR 60Hz` + **Match Dynamic Range & Frame Rate ON**; use 5GHz/6GHz Wi-Fi or USB 3.0 GbE instead of built-in 100Mbps TV RJ45 |

---

## 2. Why Infuse Triggers `HTTP 403 Forbidden` or Stalls on 4K Streams

When connecting Infuse or third-party players to a remote cloud Emby gateway across North America, Europe, Australia, or Japan, 90% of `HTTP 403` errors stem from three root causes:

1. **Proxy / Rule Split Mismatch (`GLOBAL` vs `DIRECT`)**:
   - Routing high-bitrate media stream domains through a shared proxy node triggers anti-abuse rate limits, expired IP signatures, or middlebox TLS resets.
   - **Fix**: Add explicit `DOMAIN-SUFFIX` **`DIRECT`** rules in Surge, Loon, Stash, or Clash Verge for the Emby portal and media stream endpoints so video chunks travel over your clean residential broadband.
2. **Library Mode Metadata Storm**:
   - Leaving Infuse in *Library Mode* fires thousands of parallel item/poster requests on startup, tripping gateway concurrency protection (`403` / `429`).
   - **Fix**: Edit the Emby share in Infuse and keep **Direct Mode** enabled (2-second cold start, zero full-library scraping).
3. **Stale Signed Stream URL After Long Pause**:
   - Direct-stream tokens expire after extended sleep/background suspension. Exiting to the episode detail view and pressing Play refreshes the playback session token immediately.

For complete client download links and diagnostic steps, see the [All-Platform Emby Client Documentation](https://embys.cc/en/docs/clients/) and [Troubleshooting Reference](https://embys.cc/zh/docs/troubleshooting/).
