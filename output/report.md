# iran-v2ray-finder run report

**Run timestamp:** 2026-12-15 14:01:41 UTC

## Subscription publisher

- Telegram channel: [@aghorbani_84](https://t.me/aghorbani_84)
- Each regional Mihomo profile includes a clearly labelled, non-functional DEMO entry for channel attribution.
- The Base64 subscription remains protocol-clean; no promotional text is injected into its payload.

## Pipeline totals

| Stage | Count |
|---|---|
| Raw configs fetched | 7452 |
| Parsed successfully | 5564 |
| After cleaning/dedupe | 4000 |
| TCP-reachable | 1511 |
| Selected for output | 150 |

## Per-source results

| Source | Configs | URLs ok | URLs failed |
|---|---|---|---|
| PSG | 334 | 2 | 0 |
| R3ZARAHIMI | 2497 | 2 | 0 |
| mahdibland | 4621 | 4 | 0 |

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
| 1 | 🏳️ 💥Config_jo-201 | vless | dev.rivenbrook.com | 22 | 5.8 |
| 2 | 🏁RELAY-190.93.245.2-0038 | vmess | 190.93.245.2 | 443 | 5.9 |
| 3 | 🏳️ 💥Config_jo-258 | vless | 199.181.197.1 | 2083 | 5.9 |
| 4 | 🏳️ 💥Config_jo-292 | vless | 104.19.229.21 | 2095 | 5.9 |
| 5 | 🇸🇪 SE | VLESS | @realvpnmaster #5 [fast] | vless | 185.146.173.185 | 2095 | 5.9 |
| 6 | 🏁RELAY-104.16.72.101-0861 | trojan | 104.16.72.101 | 443 | 6.0 |
| 7 | 🏁RELAY-104.16.73.213-1029 | trojan | ip.myip2.qzz.io | 443 | 6.0 |
| 8 | 🇸🇪 SE | VLESS | @free_vip3 #6 [fast] | vless | 185.146.173.58 | 8080 | 6.0 |
| 9 | 🏁RELAY-104.16.174.117-1041 | trojan | 104.16.174.117 | 443 | 6.1 |
| 10 | 🏳️ 💥Config_jo-205#1 | vless | 188.164.248.143 | 443 | 6.1 |
| 11 | 🇽🇽 XX | VLESS | @proxy_confiingir #2 [fast] | vless | securitytrails.com | 443 | 6.1 |
| 12 | 🇸🇪 SE | VLESS | @free_vip3 #4 [fast] | vless | 185.146.173.58 | 8080 | 6.1 |
| 13 | 🏁RELAY-203.30.189.191-0360 | vmess | 203.30.189.191 | 443 | 6.2 |
| 14 | 🏁RELAY-104.18.16.77-0707 | vmess | hgtrojan.zabc.net | 2083 | 6.2 |
| 15 | 🏁RELAY-104.16.174.34-1091 | trojan | 104.16.174.34 | 443 | 6.2 |
| 16 | 🏳️ 💥Config_jo-291 | vless | 104.18.139.67 | 2095 | 6.2 |
| 17 | 🇸🇪 SE | VLESS | @free_vip3 #5 [fast] | vless | 185.146.173.58 | 8080 | 6.2 |
| 18 | 🇸🇪 SE | VLESS | @realvpnmaster #4 [fast] | vless | 185.146.173.237 | 80 | 6.2 |
| 19 | 🏁RELAY-188.164.248.122-0863 | trojan | 188.164.248.122 | 443 | 6.3 |
| 20 | 🏁RELAY-104.16.174.143-1081 | trojan | 104.16.174.143 | 443 | 6.3 |

_Latency is coarse TCP-handshake time measured from GitHub runners; actual usable ranking happens client-side via the `AUTO`/`TOP20` url-test groups._
