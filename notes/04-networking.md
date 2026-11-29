# Networking

| Service | Layer | Pick it when the scenario says |
|---|---|---|
| Load Balancer | 4 | route by IP and port, protocol-agnostic |
| Application Gateway | 7 | route by URL path or host header, needs a WAF |
| Traffic Manager | DNS | route users to the best regional endpoint via DNS |
| Front Door | 7 (global) | global HTTP load balancing, CDN, WAF |
| VPN Gateway | 3 | encrypted tunnel over the public internet, managed by Azure |
| ExpressRoute | private link | private dedicated connection, not over the internet |
| VNet peering | 3 | connect two VNets privately |
| NSG | 3/4 | allow or deny traffic by IP, port, protocol |

This lab uses a self-managed WireGuard tunnel on the VM instead of VPN Gateway, to avoid the hourly gateway cost.

## From the portal

(add what you saw)
