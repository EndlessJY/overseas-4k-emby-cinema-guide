# Emby 403 / 404 & 4K Buffering Troubleshooting Guide (2026) · Emby 报错与 4K 卡顿排查清单

> Field-tested diagnostics for **Emby HTTP 403 Forbidden**, **HTTP 404 Not Found**, **TLS/SNI handshake drops**, and **evening-peak 4K remux buffering** across Apple TV 4K, iOS, macOS, and Android TV.

完整四语言排错手册请直接查看：[Emby 403 / 404 排障手册](https://embys.cc/zh/docs/troubleshooting/)（英文客户端文档：[All-Platform Emby Client Docs](https://embys.cc/en/docs/clients/)）。

---

## 1. Quick Error Code Matrix

| Symptom / Status Code | Most Common Root Cause | Immediate Fix |
| :--- | :--- | :--- |
| **HTTP 403 Forbidden** | Client UA blocked, expired session token, or proxy/VPN node flagged | Update to an official client (Infuse / SenPlayer / Yamby), sign out & re-authenticate, and bypass unnecessary proxy hops for direct media routes |
| **HTTP 404 Not Found** | Trailing slash / wrong port / path mismatch in server URL, or stale cached item in Infuse Library Mode | Verify exact `https://` scheme & port (`443` vs custom port), switch Infuse to **Direct Mode**, and refresh library |
| **Infinite Spinner on 4K HDR** | Smart TV 100Mbps Ethernet bottleneck or proxy rule routing large media streams through a slow tunnel | Switch TV from 100Mbps LAN to **5GHz Wi-Fi (or USB 3.0 Gigabit adapter)**; add media domain to DIRECT split-routing rule |
| **Subtitle Out of Sync / Missing ASS** | Built-in player lacks `libass` or transcoding burns subtitles on server | Switch to **SenPlayer** (Apple) or **Yamby + MPV core** (Android TV) with native hardware decoding |

---

## 2. Smart TV 100Mbps Ethernet Trap (Most Overlooked Cause of 4K Buffering)

Most modern 4K OLED/Mini-LED TVs (including many Sony BRAVIA and LG models) still ship with a **100Mbps RJ45 Ethernet port**. High-bitrate 4K HDR / Dolby Vision remux streams regularly spike above 85–110Mbps during complex scenes, causing micro-stutters on wired Ethernet even when your home fiber plan is 1Gbps.

- **Fix A**: Switch the TV to a dedicated **5GHz Wi-Fi 6** SSID (typically 300–600Mbps real throughput).
- **Fix B**: Use a **USB 3.0 Gigabit Ethernet adapter** (e.g., Realtek RTL8153 chipset on Android TV / Google TV) or an **Apple TV 4K Ethernet (1Gbps)** box.

---

## 3. Proxy Split-Routing Checklist

If your router or Apple TV runs Clash / Surge / Shadowrocket / Loon:
1. Keep **direct overseas streaming domains** on `DIRECT` rather than tunneling 80Mbps video streams through an intermediate proxy node.
2. Disable MITM / HTTPS decryption on video stream domains to avoid certificate pinning failures or HTTP 403 errors.
3. Verify DNS does not resolve media endpoints to stale distant PoPs (`Fake-IP` vs real local recursive resolver).

---

## 4. Further Reading

- Official Chinese Documentation Portal: https://embys.cc/zh/
- [Infuse Pro Direct Mode Configuration & Troubleshooting](https://embys.cc/zh/guides/infuse-pro-direct-mode-setup-and-sources/)
- [Apple TV 4K Player Benchmark (2026)](./apple-tv-4k-player-benchmark-2026.md)
