# IP Plan: DMZ Lab

## Networks

| Network | Address | Purpose |
|---|---|---|
| Internet side (ISP to firewall) | 203.0.113.0/29 | ISP-Router .1, firewall outside interface .2 |
| Public (NAT) addresses | 203.0.113.3 / .4 / .5 | Web, Email, File servers as seen from the Internet |
| Internet-PC network | 198.51.100.0/24 | Stands in for a visitor on the Internet |
| Firewall to Toledo router | 172.16.0.0/30 | Firewall .1, Toledo-Router .2 |
| Toledo DMZ | 172.16.10.0/24 | Public-facing servers |
| Toledo staff LAN | 10.1.10.0/24 | Company users (inside zone) |

## Devices

| Device | Interface | Address | Gateway |
|---|---|---|---|
| ISP-Router | Gi0/0 | 203.0.113.1/29 | |
| ISP-Router | Gi0/1 | 198.51.100.1/24 | |
| Toledo-Firewall (ASA 5506-X) | Gi1/1 outside, level 0 | 203.0.113.2/29 | 203.0.113.1 |
| Toledo-Firewall | Gi1/2 inside, level 100 | 172.16.0.1/30 | |
| Toledo-Firewall | Gi1/3 dmz, level 50 | 172.16.10.1/24 | |
| Toledo-Router | Gi0/0 | 172.16.0.2/30 | |
| Toledo-Router | Gi0/1 | 10.1.10.1/24 | |
| Internet-PC | NIC | 198.51.100.10/24 | 198.51.100.1 |
| Toledo-PC1 | NIC | 10.1.10.20/24 | 10.1.10.1 |
| WebServer | NIC | 172.16.10.10/24 | 172.16.10.1 |
| EmailServer | NIC | 172.16.10.11/24 | 172.16.10.1 |
| FileServer | NIC | 172.16.10.12/24 | 172.16.10.1 |

## Static NAT (DMZ to outside)

| Server | Private address | Public address | Ports allowed from the Internet |
|---|---|---|---|
| WebServer | 172.16.10.10 | 203.0.113.3 | 80, 443 |
| EmailServer | 172.16.10.11 | 203.0.113.4 | 25, 110 |
| FileServer | 172.16.10.12 | 203.0.113.5 | 21 |

## Three-site layout (final project)

Napoleon and Port Clinton each have a router, a switch, an access point and two PCs. Both routers, and Toledo-Router (Gi0/2), connect to `WAN-Switch`, which stands in for the private WAN. The layout is shown in `screenshots/network-layout-three-sites.png`. The full addressing plan for all three sites is in `final-project/SSK_Summary_Report.pdf`.
