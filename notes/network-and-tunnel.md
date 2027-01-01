# Network, VM and tunnel notes

My notes from part 2: building the Azure network, the VM, and the WireGuard link back to the home lab.

## Region

- Canada Central showed every VM size as unavailable for this subscription, including the B series. Checked South Central US and West US 2; West US 2 had the small B sizes, so the lab moved there.
- Edited the resource group "Allowed locations" assignment to West US 2. The Compliance page kept showing the old value until `az policy state trigger-scan --resource-group rg-hybrid-soc` finished. Enforcement used the new value right away.
- The size picker's "find deployable options" suggested regions without checking my policy.
- Deleted the first VNet and NSG from Canada Central and rebuilt them in West US 2.

## VNet and NSG

- `vnet-soc` 10.50.0.0/16, one subnet `snet-workload` 10.50.1.0/24. Deleted the default subnet the wizard adds, since it had no NSG.
- Private subnet on: no default outbound access. The VM gets out through its own public IP only.
- Skipped, all paid: VNet encryption, Azure Bastion, Azure Firewall, DDoS Network Protection. The NSG and the tunnel cover this lab.
- `nsg-workload` attached to the subnet. VM NIC security group set to None so all rules live in one place.
- Inbound rules, source my home IP only:
  - 100 `Allow-SSH-Home` TCP 22 (now set to Deny)
  - 110 `Allow-WireGuard-Home` UDP 51820
- The portal puts a warning icon on both because they are internet-facing ports. Expected, since they are limited to one address.

## VM

- `vm-azure-victim`, Ubuntu 24.04, Standard_B2ats_v2 (2 vCPU, 1 GB), about $0.0094/hour.
- Trusted launch with secure boot and vTPM. Standard SSD. SSH key only, user `azureuser`.
- Static public IP, deleted with the VM. Auto-shutdown at night with an email notice. Boot diagnostics on (managed storage, free).
- Private key kept outside the project folders. On Windows, OpenSSH refused it until the file was readable by my account only:
  `icacls <key> /inheritance:r /grant:r "<user>:(R)"`, then removing the remaining Administrators, SYSTEM, Authenticated Users and Users entries.

## SSH troubleshooting

- `ssh` timed out. My public IP still matched the rule, the VM was running, the NSG was on the subnet, and outbound port 22 worked from home (tested against github.com).
- Connect → Check access: "Port 22 is not accessible". The blocking rule view showed `nsg-workload` / `DefaultRule_DenyAllInBound`.
- Cause: the source port field on my SSH rule said `32`. The `/32` from the IP had gone into the wrong box. The rules list only shows destination ports, so it looked correct.
- Set source port to `*` on both rules. Check access went green and SSH worked.

## WireGuard

- VM is the listener: `wg0` 10.99.0.1/30, UDP 51820. Peer AllowedIPs are pfSense's tunnel address and the Wazuh manager only (10.99.0.2/32, 10.10.10.10/32).
- pfSense dials out: tunnel `tun_wg1` 10.99.0.2/30, listen port 51821 (51820 is taken by the remote access tunnel), keepalive 25 so the session stays open through NAT.
- Assigned `tun_wg1` as interface `AZURESOC` (static 10.99.0.2/30, MTU 1420, no gateway) to give it its own rules tab.
- Checked the WireGuard group tab first: empty. Group rules would apply to every tunnel, so a broad rule there would have given Azure access to the whole lab.
- AZURESOC rules, everything else blocked by default:
  - ICMP echo from 10.99.0.1 to AZURESOC address (test)
  - TCP from 10.99.0.1 to 10.10.10.10 ports 1514-1515
- First handshake worked once the NSG rule's source port was fixed.

## Wazuh manager address

- `nc -zv 10.10.10.10 1514` from Azure timed out even though ping to pfSense worked.
- On the manager: service running, listening on 1514 and 1515, but its address was 10.10.10.163 from DHCP. The Proxmox NIC has a new MAC, so the old lease didn't apply.
- Fixed with a DHCP static mapping in pfSense (manager MAC → 10.10.10.10, outside the .150-.199 pool) and a reboot. Kali, Ubuntu-Victim and the Suricata sensor reconnected at the same time; they had been pointing at .10 since the migration.

## pfSense leftovers from the migration

- The interface assignment prompt came up on every boot. Cause: `em1.20` and `em1.30`, VLANs from the VirtualBox build whose parent NIC no longer exists. Deleted them; the next boot was clean.
- Rules are stored against interface IDs, not names. After the migration the IDs were reused, so:
  - the new AZURESOC interface (`opt5`) came with an old "Legacy to Victims" rule
  - LEGACY (`opt1`) had the old remote access WireGuard rule
- Deleted both and changed the LEGACY rule's source from "LEGACY address" (pfSense itself) to "LEGACY subnets".
- Checked WIN, VICTIMS and ATTACKER on January 1, 2027. WIN had the old laptop VPN rule, any to any. Replaced it.

## Agent and detection test

- Manager is v4.14.7, so the agent is pinned to `wazuh-agent=4.14.7-1` and held with `apt-mark hold`.
- Enrolled over 1515 (agent 009), then "Never connected" for about a minute before the first check-in on 1514.
- Test from Run command: eight SSH logins to 127.0.0.1 as users that don't exist, with `BatchMode=yes` so nothing prompts.
- Result: 8 × rule 5710 (level 5), then rule 5712 (level 10, T1110 Brute Force, frequency 8). About one to two seconds from the log line in Azure to the alert at home.

## Found along the way, for later

- Kali, Ubuntu-Victim and the Suricata sniffing NIC all have DHCP leases on the management LAN (10.10.10.x) as well as their own zones. Attacker and victim machines should not reach the SIEM's network directly. Fixed on January 1, 2027, see part 2b in the [README](../README.md).
- The laptop remote access tunnel (`tun_wg0`) lost its interface and rules in the migration and needs to be set up again.
- Agent baseline for part 3: CIS Ubuntu 24.04 at 50%, 8 critical and 207 high vulnerabilities, mostly the `linux-azure` kernel package.
