# iran-v2ray-finder run report

**Run timestamp:** 2026-12-13 04:35:03 UTC

## Subscription publisher

- Telegram channel: [@aghorbani_84](https://t.me/aghorbani_84)
- Each regional Mihomo profile includes a clearly labelled, non-functional DEMO entry for channel attribution.
- The Base64 subscription remains protocol-clean; no promotional text is injected into its payload.

## Pipeline totals

| Stage | Count |
|---|---|
| Raw configs fetched | 6664 |
| Parsed successfully | 4829 |
| After cleaning/dedupe | 3670 |
| TCP-reachable | 1281 |
| Selected for output | 150 |

## Per-source results

| Source | Configs | URLs ok | URLs failed |
|---|---|---|---|
| PSG | 343 | 2 | 0 |
| R3ZARAHIMI | 1730 | 2 | 0 |
| mahdibland | 4591 | 4 | 0 |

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
| 1 | 🇺🇸 US | VLESS | @minovpnch #1 [fast] | vless | 151.101.129.203 | 443 | 1.6 |
| 2 | 🏳️ 💥Config_jo-178 | trojan | 199.232.78.159 | 443 | 1.6 |
| 3 | 🇺🇸 US | VLESS | @buffalo_vpn #1 [fast] | vless | 199.232.0.177 | 443 | 1.6 |
| 4 | 🏳️ 💥Config_jo-180 | trojan | ipfast.kingmna.com | 443 | 1.6 |
| 5 | 🏳️ 💥Config_jo-209 | trojan | 90.98.22.173 | 443 | 1.8 |
| 6 | 🏳️ 💥Config_jo-171 | trojan | 90.98.22.163 | 443 | 2.1 |
| 7 | 🇺🇸 US | VLESS | @free4allvpn #1 [fast] | vless | 151.101.25.242 | 80 | 2.3 |
| 8 | 🇺🇸 US | VLESS | @prrofile_purple #1 [fast] | vless | 199.232.8.223 | 443 | 3.1 |
| 9 | 🏳️ 💥Config_jo-246 | vless | 199.232.78.159 | 443 | 3.9 |
| 10 | 🏳️ 💥Config_jo-264 | vless | aisplay.ais.co.th | 80 | 5.1 |
| 11 | 🇺🇸US-129.146.190.42-1822 | trojan | 129.146.190.42 | 443 | 6.0 |
| 12 | @meliproxyy#1 | vmess | 129.146.143.80 | 48111 | 7.2 |
| 13 | 🇺🇸US-95.215.201.18-0209 | ss | 95.215.201.18 | 19999 | 7.5 |
| 14 | @proxy_online_net#4 | vmess | 129.146.77.248 | 39495 | 7.9 |
| 15 | 🇺🇸 US | VLESS | @prrofile_purple #2 [fast] | vless | 199.232.78.159 | 443 | 7.9 |
| 16 | 🇺🇸 💥Config_jo-278 | vless | sapatapanel-production-9b067995.up.railway.app | 443 | 8.5 |
| 17 | 🇸🇪 SE | VLESS | @realvpnmaster #1 [fast] | vless | 185.146.173.185 | 2095 | 8.5 |
| 18 | 🏳️ 💥Config_jo-218 | vless | 154.197.64.252 | 443 | 8.6 |
| 19 | 🏁RELAY-173.245.49.23-5438 | vmess | 173.245.49.23 | 8443 | 8.7 |
| 20 | 🇩🇪 DE | VMESS | @ir_netproxy #1 [fast] | vmess | 172.67.207.114 | 443 | 8.7 |

_Latency is coarse TCP-handshake time measured from GitHub runners; actual usable ranking happens client-side via the `AUTO`/`TOP20` url-test groups._
