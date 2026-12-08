# iran-v2ray-finder run report

**Run timestamp:** 2026-12-08 18:38:39 UTC

## Subscription publisher

- Telegram channel: [@aghorbani_84](https://t.me/aghorbani_84)
- Each regional Mihomo profile includes a clearly labelled, non-functional DEMO entry for channel attribution.
- The Base64 subscription remains protocol-clean; no promotional text is injected into its payload.

## Pipeline totals

| Stage | Count |
|---|---|
| Raw configs fetched | 6241 |
| Parsed successfully | 4402 |
| After cleaning/dedupe | 3466 |
| TCP-reachable | 1132 |
| Selected for output | 150 |

## Per-source results

| Source | Configs | URLs ok | URLs failed |
|---|---|---|---|
| PSG | 343 | 2 | 0 |
| R3ZARAHIMI | 1276 | 2 | 0 |
| mahdibland | 4622 | 4 | 0 |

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
| 1 | 🇺🇸 US | VLESS | @netmellianti #1 [fast] | vless | 23.235.33.98 | 80 | 0.9 |
| 2 | 🇺🇸 US | VLESS | @kafing_2 #2 [fast] | vless | speedtest.net | 80 | 1.0 |
| 3 | 🇺🇸 US | VLESS | @manstervpn #1 [fast] | vless | 151.101.3.8 | 80 | 1.0 |
| 4 | 🏳️ 💥Config_jo-203 | vless | ipfast.kingmna.com | 443 | 1.1 |
| 5 | 🇺🇸 US | VLESS | @deli_servers #1 [fast] | vless | www.gcore.com | 80 | 1.1 |
| 6 | 🇺🇸 US | VLESS | @minovpnch #1 [fast] | vless | 151.101.129.203 | 443 | 1.2 |
| 7 | 🏳️ 💥Config_jo-215 | vless | ipfast.kingmna.com | 443 | 1.3 |
| 8 | 🇺🇸 US | VLESS | @kafing_2 #1 [fast] | vless | speedtest.net | 80 | 1.3 |
| 9 | 🇺🇸 US | VLESS | @bored_vpn #1 [fast] | vless | ipfast.kingmna.com | 443 | 1.3 |
| 10 | 🇺🇸 US | VLESS | @buffalo_vpn #1 [fast] | vless | 199.232.0.177 | 443 | 1.3 |
| 11 | 🏳️ 💥Config_jo-178 | trojan | 199.232.78.159 | 443 | 1.4 |
| 12 | 🇺🇸 US | VLESS | @minovpnch #2 [fast] | vless | 151.101.66.219 | 443 | 1.4 |
| 13 | 🏳️ 💥Config_jo-177 | trojan | 167.82.76.7 | 443 | 1.5 |
| 14 | 🇺🇸US-129.146.99.65-0588 | trojan | starlink-us7.6send.com | 443 | 1.5 |
| 15 | 🇺🇸US-80.66.196.231-0896 | trojan | 80.66.196.231 | 443 | 1.5 |
| 16 | 🇽🇽 XX | VLESS | @mester_v2ray #6 [fast] | vless | www.speedtest.net | 443 | 1.5 |
| 17 | 🇺🇸 US | VLESS | @free4allvpn #1 [fast] | vless | 151.101.25.242 | 80 | 1.5 |
| 18 | 🇽🇽 XX | VLESS | @nepo_v2ray #5 [fast] | vless | 198.41.202.5 | 2083 | 1.5 |
| 19 | 🏁RELAY-141.101.114.134-0386 | vmess | 141.101.114.134 | 443 | 1.6 |
| 20 | 🏁RELAY-104.18.42.163-0448 | vmess | www.shopify.com | 443 | 1.6 |

_Latency is coarse TCP-handshake time measured from GitHub runners; actual usable ranking happens client-side via the `AUTO`/`TOP20` url-test groups._
