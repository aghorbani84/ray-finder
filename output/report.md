# iran-v2ray-finder run report

**Run timestamp:** 2026-12-24 06:16:00 UTC

## Subscription publisher

- Telegram channel: [@aghorbani_84](https://t.me/aghorbani_84)
- Each regional Mihomo profile includes a clearly labelled, non-functional DEMO entry for channel attribution.
- The Base64 subscription remains protocol-clean; no promotional text is injected into its payload.

## Pipeline totals

| Stage | Count |
|---|---|
| Raw configs fetched | 8623 |
| Parsed successfully | 6879 |
| After cleaning/dedupe | 4812 |
| TCP-reachable | 2175 |
| Selected for output | 150 |

## Per-source results

| Source | Configs | URLs ok | URLs failed |
|---|---|---|---|
| PSG | 334 | 2 | 0 |
| R3ZARAHIMI | 3553 | 2 | 0 |
| mahdibland | 4736 | 4 | 0 |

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
| 1 | 🇺🇸 US | VLESS | @buffalo_vpn #1 [fast] | vless | 199.232.0.177 | 443 | 1.1 |
| 2 | 🇺🇸 US | VLESS | @manstervpn #1 [fast] | vless | 151.101.3.8 | 80 | 1.2 |
| 3 | 🇺🇸 US | VLESS | @free4allvpn #1 [fast] | vless | 151.101.25.242 | 80 | 1.3 |
| 4 | 🏳️ 💥Config_jo-162 | trojan | 172.67.180.92 | 443 | 1.4 |
| 5 | 🇸🇪 SE | VLESS | @free_vip3 #4 [fast] | vless | 185.146.173.58 | 8080 | 1.4 |
| 6 | 🏳️ 💥Config_jo-176#1 | trojan | ipfaast1.kingmna.com | 443 | 1.5 |
| 7 | 🏳️ 💥Config_jo-169 | vless | 167.82.66.30 | 443 | 1.5 |
| 8 | 🇺🇸 💥Config_jo-186#1 | vless | myapp-production-29caa70c.up.railway.app | 443 | 1.5 |
| 9 | 🇽🇽 XX | VLESS | @novinology #5 [fast] | vless | mediafire.com | 2095 | 1.5 |
| 10 | 🏁RELAY-203.30.191.193-0023 | vmess | 203.30.191.193 | 443 | 1.6 |
| 11 | 🇺🇸 💥Config_jo-111 | ss | 38.107.226.194 | 19999 | 1.6 |
| 12 | 🏳️ 💥Config_jo-177#1 | trojan | 167.82.64.46 | 443 | 1.6 |
| 13 | 🇺🇸US-165.215.250.14-1098 | trojan | 165.215.250.14 | 443 | 1.6 |
| 14 | 🇽🇽 XX | VLESS | @shadowsocksshop #1 [fast] | vless | sub.shadowsokstes.workers.dev | 2096 | 1.6 |
| 15 | 🇽🇽 XX | VLESS | @customizev2ray #5 [fast] | vless | 188.114.98.224 | 2095 | 1.6 |
| 16 | 🏁RELAY-172.64.154.222-7475 | vmess | 172.64.154.222 | 443 | 1.7 |
| 17 | 🇽🇽 XX | VMESS | @proxy48 #1 [fast] | vmess | 172.66.213.38 | 443 | 1.7 |
| 18 | 🏳️ 💥Config_jo-182 | trojan | ipfaast1.kingmna.com | 443 | 1.7 |
| 19 | 🏳️ 💥Config_jo-240#1 | vless | 172.67.74.177 | 2083 | 1.7 |
| 20 | 🏳️ 💥Config_jo-253 | vless | 185.193.30.94 | 2083 | 1.7 |

_Latency is coarse TCP-handshake time measured from GitHub runners; actual usable ranking happens client-side via the `AUTO`/`TOP20` url-test groups._
