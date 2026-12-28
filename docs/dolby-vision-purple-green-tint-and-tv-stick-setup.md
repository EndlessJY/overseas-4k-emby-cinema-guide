# Fixing Dolby Vision Profile 5 Purple/Green Tint, TV Stick Setup & Infuse Alternatives (2026 Guide)

Practical troubleshooting notes for overseas living-room 4K Emby setups covering Dolby Vision color-space mismatches, non-Apple TV streaming sticks, Infuse Pro alternatives, and multi-device household concurrency.

## 1. Why Dolby Vision Profile 5 Shows Purple or Green Tint

Dolby Vision Profile 5 uses a proprietary IPTPQc2 color representation without an HDR10 fallback layer. When a player or HDMI chain strips the dynamic metadata or forces standard YCbCr output on an unsupported display, skin tones shift green and highlights turn magenta.

Quick checklist to resolve it:
- **Apple TV 4K**: Set Format to `4K SDR (60Hz)` and enable both **Match Dynamic Range** and **Match Frame Rate**. Avoid forcing `4K Dolby Vision` globally.
- **LG / Sony OLED TVs**: Verify HDMI Deep Color / Enhanced Format is turned ON for the specific HDMI port in use, and route through a certified Ultra High Speed HDMI 2.1 cable.
- **Player Core**: Prefer players with native Profile 5 / Profile 8 tone-mapping support instead of browser transcoding.

Full step-by-step walkthrough:
- English: [Fix Dolby Vision Purple & Green Screen on Emby, Apple TV & OLED](https://embys.cc/en/guides/fix-dolby-vision-purple-green-screen-emby-apple-tv-oled/)
- 中文版: [杜比视界绿紫屏偏色终极排障指南](https://embys.cc/zh/guides/fix-dolby-vision-purple-green-screen-emby-apple-tv-oled/)

## 2. Apple TV Player Alternatives to Infuse Pro

If you want faster cold-start library browsing, built-in danmaku/ASS subtitle rendering, or lower subscription cost alongside Apple TV 4K:
- **SenPlayer**: Strong native Dolby Vision & ASS/SSA subtitle handling with fast startup against large Emby libraries.
- **Fileball**: Flexible direct-play client across iOS, macOS, and tvOS with clean folder browsing.
- **Infuse Pro (Direct Mode)**: Still the benchmark when paired with Direct Mode to skip heavy local metadata caching.

Detailed matrix: [Infuse Pro Alternatives on Apple TV — SenPlayer vs Fileball vs Emby](https://embys.cc/en/guides/infuse-pro-alternative-apple-tv-senplayer-fileball-emby/)

## 3. Fire TV Stick, Google TV & LG OLED Setup Notes

Many smart TVs ship with 100Mbps RJ45 Ethernet ports that choke high-bitrate 4K remuxes. On Fire TV Stick 4K Max, Chromecast / Google TV Streamer, and LG webOS OLED sets:
- Prefer **5GHz Wi-Fi** (WPA2/WPA3, 80MHz channel) or a **USB 3.0 Gigabit Ethernet adapter** when supported.
- Disable forced server-side video transcoding so the client chip performs native hardware decoding.

Setup reference: [Fire TV Stick, Google TV & LG OLED Living-Room Setup Guide](https://embys.cc/en/guides/fire-tv-stick-google-tv-lg-oled-chinese-drama-setup/)

## 4. Multi-Device Household Concurrency Tips

When multiple rooms stream 4K simultaneously, the biggest bottleneck is rarely server CPU if clients direct-play — it is proxy routing overhead and device limit collisions. Route media-server domains DIRECT in local split-tunnel rules and stagger background library scans off evening peak hours.

More docs and troubleshooting guides: [HKAIEmby Official Portal](https://embys.cc/en/)
