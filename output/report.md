# iran-v2ray-finder run report

**Run timestamp:** 2026-11-29 07:36:37 UTC

## Subscription publisher

- Telegram channel: [@aghorbani_84](https://t.me/aghorbani_84)
- Each regional Mihomo profile includes a clearly labelled, non-functional DEMO entry for channel attribution.
- The Base64 subscription remains protocol-clean; no promotional text is injected into its payload.

## Pipeline totals

| Stage | Count |
|---|---|
| Raw configs fetched | 6169 |
| Parsed successfully | 4495 |
| After cleaning/dedupe | 3542 |
| TCP-reachable | 1190 |
| Selected for output | 150 |

## Per-source results

| Source | Configs | URLs ok | URLs failed |
|---|---|---|---|
| PSG | 342 | 2 | 0 |
| R3ZARAHIMI | 1307 | 2 | 0 |
| mahdibland | 4520 | 4 | 0 |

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
| 1 | 🏳️ 💥Config_jo-214 | vless | ipfast.kingmna.com | 443 | 4.6 |
| 2 | 🏳️ 💥Config_jo-167 | trojan | ipfast.kingmna.com | 443 | 4.6 |
| 3 | 🏳️ 💥Config_jo-238 | vless | ipfast.kingmna.com | 443 | 4.7 |
| 4 | 🏳️ 💥Config_jo-238#1 | vless | 162.159.13.71 | 443 | 4.7 |
| 5 | 🏳️ 💥Config_jo-181 | trojan | 167.82.64.7 | 443 | 4.8 |
| 6 | 🏁RELAY-162.159.15.39-0800 | trojan | 162.159.15.39 | 8443 | 4.8 |
| 7 | 🏳️ 💥Config_jo-258 | vless | chatgpt.com | 8443 | 4.8 |
| 8 | 🏁RELAY-104.18.152.149-0863 | trojan | 104.18.152.149 | 443 | 4.8 |
| 9 | 🇺🇸 US | VLESS | @Proxymelimon #2 [fast] | vless | ipfast.kingmna.com | 443 | 4.8 |
| 10 | 🇨🇦 CA | VLESS | @jokerv2ray #1 [fast] | vless | 23.227.60.12 | 2096 | 4.8 |
| 11 | 🇺🇸 US | VLESS | @minovpnch #1 [fast] | vless | 151.101.129.203 | 443 | 4.8 |
| 12 | 🇸🇪 SE | VLESS | @minovpnch #1 [fast] | vless | 185.146.173.200 | 8880 | 4.8 |
| 13 | 🇽🇽 XX | VLESS | @nepo_v2ray #5 [fast] | vless | 198.41.202.5 | 2083 | 4.8 |
| 14 | 🇺🇸 US | VLESS | @buffalo_vpn #1 [fast] | vless | 199.232.0.177 | 443 | 4.8 |
| 15 | 🇺🇸 US | VLESS | @manstervpn #1 [fast] | vless | 151.101.3.8 | 80 | 4.8 |
| 16 | 🇽🇽 XX | VLESS | @manstervpn #4 [fast] | vless | 104.16.60.8 | 443 | 4.8 |
| 17 | 🇽🇽 XX | VLESS | @goldenshiinevpn #1 [fast] | vless | 104.21.12.150 | 8443 | 4.8 |
| 18 | 🇸🇪 SE | VLESS | @realvpnmaster #5 [fast] | vless | 185.146.173.185 | 2095 | 4.8 |
| 19 | 🏁RELAY-1.1.1.1-0651 | vmess | 1.1.1.1 | 443 | 4.9 |
| 20 | 🏁RELAY-104.18.42.163-0393 | vmess | www.shopify.com | 443 | 4.9 |

_Latency is coarse TCP-handshake time measured from GitHub runners; actual usable ranking happens client-side via the `AUTO`/`TOP20` url-test groups._
