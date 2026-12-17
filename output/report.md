# iran-v2ray-finder run report

**Run timestamp:** 2026-12-17 13:16:54 UTC

## Subscription publisher

- Telegram channel: [@aghorbani_84](https://t.me/aghorbani_84)
- Each regional Mihomo profile includes a clearly labelled, non-functional DEMO entry for channel attribution.
- The Base64 subscription remains protocol-clean; no promotional text is injected into its payload.

## Pipeline totals

| Stage | Count |
|---|---|
| Raw configs fetched | 8118 |
| Parsed successfully | 6223 |
| After cleaning/dedupe | 4304 |
| TCP-reachable | 1718 |
| Selected for output | 150 |

## Per-source results

| Source | Configs | URLs ok | URLs failed |
|---|---|---|---|
| PSG | 332 | 2 | 0 |
| R3ZARAHIMI | 3070 | 2 | 0 |
| mahdibland | 4716 | 4 | 0 |

## Protocols in final selection

| Protocol | Nodes |
|---|---|
| vless | 77 |
| vmess | 25 |
| trojan | 25 |
| ss | 22 |
| hysteria2 | 1 |

## Top 20 fastest nodes (TCP connect, ms)

| # | Name | Protocol | Server | Port | Latency (ms) |
|---|---|---|---|---|---|
| 1 | 🇺🇸 💥Config_jo-245#1 | vless | vl.005.node-for-bigairport.com | 443 | 1.8 |
| 2 | 🇺🇸 💥Config_jo-246#1 | vless | vl.030.node-for-bigairport.com | 443 | 2.1 |
| 3 | 🏁RELAY-104.17.121.43-0969 | trojan | 104.17.121.43 | 443 | 5.6 |
| 4 | 🏳️ 💥Config_jo-222#1 | vless | 6izx53eiuuzs.sandy-canyon-9143.workers.dev | 443 | 5.7 |
| 5 | 🏁RELAY-141.101.114.150-0040 | vmess | 141.101.114.150 | 443 | 5.8 |
| 6 | 🇽🇽 XX | VLESS | @ai_duet #3 [fast] | vless | 173.245.59.191 | 8443 | 5.8 |
| 7 | 🏁RELAY-172.64.152.150-7593 | vmess | 172.64.152.150 | 443 | 5.9 |
| 8 | 🏁RELAY-104.18.152.161-0983 | trojan | 104.18.152.161 | 443 | 5.9 |
| 9 | 🏳️ 💥Config_jo-241 | vless | freesocks.work | 2083 | 5.9 |
| 10 | 🏁RELAY-104.18.152.113-1127 | trojan | 104.18.152.113 | 443 | 5.9 |
| 11 | 🏳️ 💥Config_jo-257 | vless | 104.16.117.43 | 2083 | 5.9 |
| 12 | 🇽🇽 XX | VLESS | @artemis_vpn_free #4 [fast] | vless | ger.huge-b.com | 8880 | 5.9 |
| 13 | Protocol-Fast | vmess | 188.114.96.19 | 2095 | 6.0 |
| 14 | 🏁RELAY-188.114.99.11-0096 | vmess | 188.114.99.11 | 443 | 6.0 |
| 15 | 🏁RELAY-104.18.11.110-1122 | trojan | 104.18.11.110 | 443 | 6.0 |
| 16 | 🏁RELAY-172.67.222.46-0441 | vmess | 172.67.222.46 | 80 | 6.0 |
| 17 | 🏳️ 💥Config_jo-222#2 | vless | 104.18.53.172 | 8443 | 6.0 |
| 18 | 🏁RELAY-173.245.49.10-2231 | vmess | 173.245.49.10 | 8443 | 6.0 |
| 19 | 🇽🇽 XX | VLESS | @lockey_vpn #4 [fast] | vless | www.speedtest.net | 8880 | 6.0 |
| 20 | 🇺🇸 US | VMESS | @mi_pn_official #1 [fast] | vmess | auth.speedtest.net | 443 | 6.0 |

_Latency is coarse TCP-handshake time measured from GitHub runners; actual usable ranking happens client-side via the `AUTO`/`TOP20` url-test groups._
