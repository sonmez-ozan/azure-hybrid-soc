# pfSense side of the Azure tunnel

pfSense stores WireGuard settings in its own config, so these are the values entered in the web UI.

## Tunnel (VPN → WireGuard → Tunnels)

| Setting | Value |
|---|---|
| Tunnel | `tun_wg1` |
| Description | azure-soc |
| Listen port | 51821 |
| Interface address | 10.99.0.2/30 |
| Keys | generated in pfSense |

## Peer (VPN → WireGuard → Peers)

| Setting | Value |
|---|---|
| Description | azure-vm |
| Endpoint | `<AZURE_VM_PUBLIC_IP>`, port 51820 |
| Keep alive | 25 |
| Public key | `<VM_PUBLIC_KEY>` |
| Allowed IPs | 10.99.0.1/32 |

## Interface (Interfaces → Assignments)

| Setting | Value |
|---|---|
| Name | AZURESOC |
| IPv4 | static 10.99.0.2/30, no upstream gateway |
| MTU | 1420 |

## Firewall rules (Firewall → Rules → AZURESOC)

| Action | Protocol | Source | Destination | Port | Purpose |
|---|---|---|---|---|---|
| Pass | ICMP echo request | 10.99.0.1 | AZURESOC address | | tunnel test |
| Pass | TCP | 10.99.0.1 | 10.10.10.10 | 1514-1515 | Wazuh agent to manager |

Anything else from the tunnel hits pfSense's default block. The WireGuard group tab stays empty, because rules there apply to every tunnel.
