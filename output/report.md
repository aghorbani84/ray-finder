# iran-v2ray-finder run report

**Run timestamp:** 2026-12-10 03:13:46 UTC

## Subscription publisher

- Telegram channel: [@aghorbani_84](https://t.me/aghorbani_84)
- Each regional Mihomo profile includes a clearly labelled, non-functional DEMO entry for channel attribution.
- The Base64 subscription remains protocol-clean; no promotional text is injected into its payload.

## Pipeline totals

| Stage | Count |
|---|---|
| Raw configs fetched | 6245 |
| Parsed successfully | 4522 |
| After cleaning/dedupe | 3545 |
| TCP-reachable | 1169 |
| Selected for output | 150 |

## Per-source results

| Source | Configs | URLs ok | URLs failed |
|---|---|---|---|
| PSG | 344 | 2 | 0 |
| R3ZARAHIMI | 1350 | 2 | 0 |
| mahdibland | 4551 | 4 | 0 |

## Protocols in final selection

| Protocol | Nodes |
|---|---|
| vless | 78 |
| vmess | 25 |
| trojan | 25 |
| ss | 22 |

## Top 20 fastest nodes (TCP connect, ms)

| # | Name | Protocol | Server | Port | Latency (ms) |
|---|---|---|---|---|---|
| 1 | 🇺🇸 US | VLESS | @buffalo_vpn #1 [fast] | vless | 199.232.0.177 | 443 | 5.4 |
| 2 | 🏁RELAY-170.114.45.6-0660 | vmess | support.zoom.us | 8080 | 5.5 |
| 3 | 🏁RELAY-162.159.253.41-0895 | trojan | 162.159.253.41 | 443 | 5.5 |
| 4 | 🇺🇸 US | VLESS | @goldenshiinevpn #1 [fast] | vless | 104.31.16.36 | 443 | 5.5 |
| 5 | 🏁RELAY-1.1.1.1-0697 | vmess | 1.1.1.1 | 443 | 5.6 |
| 6 | 🏁RELAY-162.159.39.153-0831 | trojan | 162.159.39.153 | 443 | 5.6 |
| 7 | 🏳️ 💥Config_jo-215 | vless | ipfast.kingmna.com | 443 | 5.6 |
| 8 | 🏁RELAY-104.19.64.105-0896 | trojan | 104.19.64.105 | 443 | 5.6 |
| 9 | 🏳️ 💥Config_jo-228 | vless | volem-9nd9.gizav-ya55m8.workers.dev | 2086 | 5.6 |
| 10 | 🏳️ 💥Config_jo-208 | vless | 104.24.92.11 | 2087 | 5.6 |
| 11 | 🏳️ 💥Config_jo-231#2 | vless | 104.21.61.136 | 8443 | 5.6 |
| 12 | 🇽🇽 XX | VLESS | @lockey_vpn #4 [fast] | vless | www.speedtest.net | 8880 | 5.6 |
| 13 | 🇽🇽 XX | VLESS | @lockey_vpn #3 [fast] | vless | www.speedtest.net | 8880 | 5.6 |
| 14 | 🇺🇸 US | VLESS | @novinology #1 [fast] | vless | 104.31.16.65 | 2095 | 5.6 |
| 15 | 🇽🇽 XX | VLESS | @iran_access #2 [fast] | vless | 172.66.44.254 | 2053 | 5.6 |
| 16 | 🇽🇽 XX | VLESS | @iran_access #5 [fast] | vless | 104.18.1.125 | 2086 | 5.6 |
| 17 | 🇽🇽 XX | VLESS | @artemis_vpn_free #5 [fast] | vless | de.huge-b.com | 8880 | 5.6 |
| 18 | 🇸🇪 SE | VLESS | @realvpnmaster #2 [fast] | vless | 185.146.173.24 | 8880 | 5.6 |
| 19 | 🇺🇸US-172.111.38.72-0240 | ss | 172.111.38.72 | 19999 | 5.7 |
| 20 | @ConfigV2RayNG 🇺🇸 | vmess | 104.21.91.53 | 8443 | 5.7 |

_Latency is coarse TCP-handshake time measured from GitHub runners; actual usable ranking happens client-side via the `AUTO`/`TOP20` url-test groups._
