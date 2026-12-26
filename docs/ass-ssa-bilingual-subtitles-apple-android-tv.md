# ASS/SSA Bilingual Subtitles & Danmaku Overlay Guide for Apple TV 4K & Android TV (2026)

> Maintained by **[HKAIEmby Technical Guides (`embys.cc`)](https://embys.cc/en/)** — client-side rendering notes for complex ASS/SSA typeset subtitles, bilingual font fallback, HDR subtitle luminance, and real-time Danmaku overlays across **Apple TV 4K** and **Android TV / Sony BRAVIA**.

## 1. Why Complex ASS/SSA Subtitles Desync or Lose Styling on TV Clients

Standard SRT subtitles contain plain text and timestamps, whereas **ASS/SSA (Advanced SubStation Alpha)** tracks embed vector positioning, multi-layer karaoke/sign typesetting, custom CJK font attachments, and alpha-channel transparency. When a TV player falls back to server-side subtitle burn-in instead of client-side `libass` / MPV rendering:

1. The server is forced to transcode the 4K HEVC / Dolby Vision video stream in real time, destroying HDR metadata and introducing startup buffering.
2. Dual-line Chinese/English subtitles often clip or overlap if font-attachment lookup is disabled in the client.

## 2. Best Client Settings by Platform (Zero Server Transcoding)

| Device Platform | Recommended Client | ASS/SSA & Danmaku Capability | Key Configuration Step |
| :--- | :--- | :--- | :--- |
| **Apple TV 4K (tvOS)** | **SenPlayer** / **Forward** | Full `libass` vector styling + native Danmaku overlay support | Enable *Embedded Fonts* + set HDR Subtitle Brightness to `70%–80%` to avoid OLED blooming |
| **Apple TV 4K (tvOS)** | **Infuse Pro 7.7+** | Clean Direct Mode HDR/Dolby Vision + external SRT/ASS rendering | Use **Direct Mode** + reduce subtitle white-point intensity inside Dolby Vision scenes |
| **Android TV / Google TV** | **Yamby** / **AfuseKt** | Full **MPV Core** `libass` hardware-composited rendering + Danmaku | Switch player kernel from ExoPlayer to **MPV** (`Hardware Decoding: mediacodec-copy`) |

- Full step-by-step Danmaku & Apple TV client walkthrough (English): [Apple TV 4K Emby Danmaku & Subtitle Guide (Infuse Pro vs. SenPlayer)](https://embys.cc/en/guides/emby-danmaku-apple-tv-infuse-senplayer/)
- 中文版弹幕与特效字幕配置指南：[Apple TV / Infuse / SenPlayer 开启 Emby 弹幕与特效字幕实测教程](https://embys.cc/zh/guides/emby-danmaku-apple-tv-infuse-senplayer/)
- Android TV MPV kernel tuning: [Android TV / Sony BRAVIA / Shield TV Yamby & AfuseKt 4K Guide](https://embys.cc/en/guides/android-tv-yamby-afusekt-4k-cinema-guide/)

## 3. Troubleshooting Missing Fonts, Garbled Boxes (□) & HTTP 403 Subtitle Fetch Errors

1. **Garbled CJK Squares (`□□□`) on Android TV**: ExoPlayer strips custom MKV font attachments on several smart TV firmwares. Switching **Yamby** to the **MPV** playback engine immediately loads embedded `.ttf`/`.otf` attachments inside MKV containers.
2. **Blinding White Subtitles in Dolby Vision / HDR10**: Set subtitle color to light grey (`#CCCCCC` or `75%` opacity) so bright dialogue lines do not trigger aggressive local-dimming halos on OLED/Mini-LED panels.
3. **External `.ass` Track Fails With HTTP 403 / Timeout**: Ensure your local router or proxy rule routes Emby media and subtitle endpoints via **DIRECT** connection rather than bouncing through third-party web proxies. See the full [Emby 403 / 404 & Network Troubleshooting Handbook](https://embys.cc/zh/docs/troubleshooting/) and [All-Platform Client Index](https://embys.cc/en/docs/clients/).
