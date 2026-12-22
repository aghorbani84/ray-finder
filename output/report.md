# iran-v2ray-finder run report

**Run timestamp:** 2026-12-22 14:12:52 UTC

## Subscription publisher

- Telegram channel: [@aghorbani_84](https://t.me/aghorbani_84)
- Each regional Mihomo profile includes a clearly labelled, non-functional DEMO entry for channel attribution.
- The Base64 subscription remains protocol-clean; no promotional text is injected into its payload.

## Pipeline totals

| Stage | Count |
|---|---|
| Raw configs fetched | 8711 |
| Parsed successfully | 6862 |
| After cleaning/dedupe | 4666 |
| TCP-reachable | 2126 |
| Selected for output | 150 |

## Per-source results

| Source | Configs | URLs ok | URLs failed |
|---|---|---|---|
| PSG | 341 | 2 | 0 |
| R3ZARAHIMI | 3593 | 2 | 0 |
| mahdibland | 4777 | 4 | 0 |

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
| 1 | 🇺🇸 US | VLESS | @minovpnch #2 [fast] | vless | 151.101.66.219 | 443 | 1.1 |
| 2 | 🇺🇸 US | VLESS | @buffalo_vpn #1 [fast] | vless | 199.232.0.177 | 443 | 1.1 |
| 3 | 🏳️ 💥Config_jo-210#1 | vless | 108.162.194.135 | 443 | 1.2 |
| 4 | 🏳️ 💥Config_jo-211#3 | vless | 199.232.20.113 | 443 | 1.2 |
| 5 | 🏳️ 💥Config_jo-173 | trojan | ipfast.kingmna.com | 443 | 1.3 |
| 6 | 🏁RELAY-104.17.121.71-1019 | trojan | 104.17.121.71 | 443 | 1.3 |
| 7 | 🇺🇸 US | VLESS | @free4allvpn #1 [fast] | vless | 151.101.25.242 | 80 | 1.3 |
| 8 | 🇷🇺 💥Config_jo-208 | vless | rail-data.top | 443 | 1.4 |
| 9 | 🏁RELAY-190.93.246.2-0014 | vmess | 190.93.246.2 | 443 | 1.4 |
| 10 | 🇺🇸 💥Config_jo-104#2 | ss | 38.107.226.107 | 19999 | 1.4 |
| 11 | 🏳️ 💥Config_jo-178 | trojan | ipfaast2.kingmna.com | 443 | 1.4 |
| 12 | 🏁RELAY-104.17.177.143-1017 | trojan | 104.17.177.143 | 443 | 1.4 |
| 13 | 🏳️ 💥Config_jo-225 | vless | 199.232.78.120 | 443 | 1.4 |
| 14 | 🇽🇽 XX | VLESS | @mester_v2ray #1 [fast] | vless | 104.18.218.118 | 443 | 1.4 |
| 15 | 🇸🇨 SC | VLESS | @tanhanet #1 [fast] | vless | 45.130.125.160 | 443 | 1.4 |
| 16 | 🏁RELAY-104.18.152.210-1016 | trojan | 104.18.152.210 | 443 | 1.5 |
| 17 | 🏁RELAY-104.16.183.101-8976 | trojan | 104.16.183.101 | 443 | 1.5 |
| 18 | 🏳️ 💥Config_jo-169 | vless | 167.82.66.30 | 443 | 1.5 |
| 19 | 🏳️ 💥Config_jo-170 | vless | 90.98.1.104 | 443 | 1.5 |
| 20 | 🏳️ 💥Config_jo-168 | vless | 90.98.32.6 | 443 | 1.5 |

_Latency is coarse TCP-handshake time measured from GitHub runners; actual usable ranking happens client-side via the `AUTO`/`TOP20` url-test groups._
