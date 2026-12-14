# iran-v2ray-finder run report

**Run timestamp:** 2026-12-14 14:19:10 UTC

## Subscription publisher

- Telegram channel: [@aghorbani_84](https://t.me/aghorbani_84)
- Each regional Mihomo profile includes a clearly labelled, non-functional DEMO entry for channel attribution.
- The Base64 subscription remains protocol-clean; no promotional text is injected into its payload.

## Pipeline totals

| Stage | Count |
|---|---|
| Raw configs fetched | 7234 |
| Parsed successfully | 5354 |
| After cleaning/dedupe | 3906 |
| TCP-reachable | 1461 |
| Selected for output | 150 |

## Per-source results

| Source | Configs | URLs ok | URLs failed |
|---|---|---|---|
| PSG | 337 | 2 | 0 |
| R3ZARAHIMI | 2260 | 2 | 0 |
| mahdibland | 4637 | 4 | 0 |

## Protocols in final selection

| Protocol | Nodes |
|---|---|
| vless | 77 |
| vmess | 24 |
| trojan | 24 |
| ss | 22 |
| hysteria2 | 3 |

## Top 20 fastest nodes (TCP connect, ms)

| # | Name | Protocol | Server | Port | Latency (ms) |
|---|---|---|---|---|---|
| 1 | 🇺🇸 💥Config_jo-245#2 | vless | vl.005.node-for-bigairport.com | 443 | 1.8 |
| 2 | 🇺🇸 💥Config_jo-246#1 | vless | vl.030.node-for-bigairport.com | 443 | 1.8 |
| 3 | 🏳️ 💥Config_jo-251 | vless | 172.66.157.141 | 2083 | 5.9 |
| 4 | 🏁RELAY-104.17.121.43-0935 | trojan | 104.17.121.43 | 443 | 6.0 |
| 5 | 🇽🇽 XX | VLESS | @customizev2ray #6 [fast] | vless | 188.114.98.224 | 2095 | 6.0 |
| 6 | 🇽🇽 XX | VLESS | @nepo_v2ray #5 [fast] | vless | 198.41.202.5 | 2083 | 6.0 |
| 7 | 🏁RELAY-188.114.99.10-0071 | vmess | 188.114.99.10 | 443 | 6.1 |
| 8 | 🏁RELAY-104.18.39.91-0902 | trojan | 104.18.39.91 | 8443 | 6.1 |
| 9 | 🏳️ 💥Config_jo-278 | vless | aisplay.ais.co.th | 80 | 6.1 |
| 10 | 🇽🇽 XX | VLESS | @iran_access #1 [fast] | vless | 172.67.199.19 | 2086 | 6.1 |
| 11 | 🇽🇽 XX | VLESS | @diamondproxytm #2 [fast] | vless | 104.18.203.232 | 2095 | 6.1 |
| 12 | 🏁RELAY-190.93.245.3-0060 | vmess | 190.93.245.3 | 443 | 6.2 |
| 13 | 🏁RELAY-172.67.222.46-0454 | vmess | 172.67.222.46 | 80 | 6.2 |
| 14 | 🏁RELAY-172.64.148.165-0881 | trojan | 172.64.148.165 | 8443 | 6.2 |
| 15 | 🏳️ 💥Config_jo-232 | vless | mybb.com | 443 | 6.2 |
| 16 | 🇽🇽 XX | VLESS | @ai_duet #3 [fast] | vless | 173.245.59.191 | 8443 | 6.2 |
| 17 | 🇽🇽 XX | VLESS | @iran_access #4 [fast] | vless | 104.18.59.70 | 2053 | 6.2 |
| 18 | ConfigV2RayNG 🇺🇸 | vmess | 104.24.0.1 | 8443 | 6.3 |
| 19 | 🏁RELAY-104.18.43.29-0873 | trojan | 104.18.43.29 | 8443 | 6.3 |
| 20 | 🇺🇸 1093 | Join➡️ConfigV2RayNG | vmess | 172.67.190.164 | 443 | 6.3 |

_Latency is coarse TCP-handshake time measured from GitHub runners; actual usable ranking happens client-side via the `AUTO`/`TOP20` url-test groups._
