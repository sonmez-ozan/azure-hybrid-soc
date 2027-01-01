# azure-hybrid-soc

Project 4 of my home SOC lab: extending the on-prem Wazuh SIEM from [soc-lab-wazuh](https://github.com/sonmez-ozan/soc-lab-wazuh) into Azure.

The goal: an Azure VM reports back to the Wazuh server at home over a WireGuard tunnel, Wazuh also pulls Azure Activity Logs, Entra ID sign-in logs and network flow logs, and I compare what it catches against Microsoft Defender for Cloud.

## Status

| Part | What | Status |
|---|---|---|
| 1 | Subscription structure, resource group, Azure Policy | Done |
| 2 | VNet, NSG, VM, WireGuard tunnel, Wazuh agent | Done |
| 2b | Home side: zone isolation review | Done |
| 3 | Defender for Cloud, Log Analytics, flow logs, VM hardening | Next |
| 4 | Wazuh Azure module, attack simulation, detections | Planned |
| 5 | Bicep, cost guardrails, write-up | Planned |

## Architecture

```
Azure, West US 2                              Home lab, Proxmox

vnet-soc 10.50.0.0/16                         pfSense
  snet-workload 10.50.1.0/24                    AZURESOC interface (tun_wg1)
  NSG: UDP 51820 from home IP only              10.99.0.2/30, dials out to Azure

vm-azure-victim                               Wazuh manager
  wg0 10.99.0.1/30    ◄──── WireGuard ────►     10.10.10.10
  Wazuh agent         ───── TCP 1514/1515 ──►   (only port pfSense allows in)
```

The tunnel is the only path between the two sides, and it only carries agent traffic to the Wazuh manager. Nothing else in the home lab is reachable from Azure.

## Part 1: governance and policy

Everything for this project lives in one resource group, `rg-hybrid-soc`, tagged `project=hybrid-soc` and `owner=ozan`, with an Azure Policy assignment that limits where resources can be created. The lab started in Canada Central and moved to West US 2 in part 2 (see below).

**What I found**

- **My subscription already had a location policy I didn't create.** Azure for Students assigns "Allowed resource deployment regions" at subscription level, limiting deployments to five regions. My first resource group policy allowed only East US, which isn't on that list. Policies stack top-down and a resource has to pass all of them, so the combination allowed nothing.

  ![Subscription region policy](screenshots/policy-subscription-allowed-regions.png)

- **Both layers enforce independently.** West US 2 was allowed by the subscription but denied by my resource group policy at the time. East US was rejected by the subscription policy before my policy was even checked.

  ![West US 2 denied by my resource group policy](screenshots/policy-deny-westus2-rg-policy.png)

- **The location policy doesn't cover resource groups.** A test resource group in East US was created without any error. The built-in "Allowed locations" policy skips resource groups; there is a separate "Allowed locations for resource groups" policy for that. A resource group only stores metadata, but it's an easy gap to miss.

  ![Resource group created outside the allowed regions](screenshots/policy-rg-location-not-enforced.png)

- **My account has two Owner role assignments on the subscription,** both from the Azure for Students setup. Not a problem here, but the kind of duplicate an access review should catch. I'll come back to it in the identity project.

- **Defender for Cloud's baseline was already assigned.** The "ASC Default" initiative (Microsoft Cloud Security Benchmark) shows 20 of 218 policies non-compliant before I built anything. That's the starting point for part 3.

## Part 2: network, VM and the tunnel home

**What I built**

- `vnet-soc` (10.50.0.0/16) with one subnet, `snet-workload` (10.50.1.0/24). Private subnet is on, so the VM has no default outbound access and only gets out through its own public IP. Bastion, Azure Firewall and DDoS Protection are off; all three are paid and the NSG plus the tunnel cover what this lab needs.
- `nsg-workload` on the subnet, not on the NIC, so there is one place to read the rules. Two inbound rules, both limited to my home IP: SSH for setup and UDP 51820 for WireGuard. SSH is now set to Deny; I use Run command in the portal when I need a shell.
- `vm-azure-victim`: Ubuntu 24.04, Standard_B2ats_v2, Trusted launch (secure boot and vTPM), SSH key only, auto-shutdown at night.
- A WireGuard tunnel from pfSense to the VM, assigned in pfSense as its own interface (`AZURESOC`) with two rules: ICMP to pfSense's tunnel address for testing, and TCP 1514-1515 to the Wazuh manager. pfSense dials out to Azure, so nothing at home is exposed to the internet.
- The Wazuh agent (4.14.7, same as the manager, held with `apt-mark hold`) on the VM, enrolled over the tunnel.

![VNet review](screenshots/network-vnet-review.png)

![NSG inbound rules](screenshots/network-nsg-inbound-rules.png)

![pfSense tunnel and peer](screenshots/wireguard-pfsense-tunnel-and-peer.png)

![pfSense rules on the AZURESOC interface](screenshots/pfsense-azuresoc-firewall-rules.png)

**What I found**

- **Canada Central had no VM sizes for my subscription.** Every size showed as unavailable, so I moved the lab to West US 2 and updated the resource group policy. The portal's "find deployable options" suggestions ignored my policy and offered regions it would have denied.

- **SSH timed out with a correct-looking rule.** Connect → Check access traced it to `DefaultRule_DenyAllInBound`. The cause was the `/32` ending up in the *source port* field, so the rule only matched traffic from port 32. The rules list doesn't show source ports, which is why it looked fine. Setting it to `*` fixed it, and I checked the WireGuard rule for the same mistake.

  ![NSG diagnostic and the source port mistake](screenshots/troubleshooting-nsg-source-port.png)

- **The tunnel came up but the agent ports timed out.** After the move from VirtualBox to Proxmox, the Wazuh manager's NIC had a new MAC, and DHCP gave it 10.10.10.163 instead of 10.10.10.10. The other lab agents had been failing quietly for the same reason. A DHCP static mapping in pfSense put it back on .10, and all agents reconnected.

- **pfSense had leftovers from the migration.** Two old `em1` VLANs triggered the interface assignment prompt on every boot. Firewall rules were saved against interface IDs (`opt1`, `opt5`), so when IDs were reused, old rules showed up on the wrong tabs: the new AZURESOC interface came with a LEGACY rule, and LEGACY had an old WireGuard rule. I deleted the VLANs and the stray rules and fixed the LEGACY rule's source.

**Verification**

The tunnel handshakes, pfSense answers ping, both agent ports connect, and the manager lists the VM as active:

![Tunnel and agent checks](screenshots/wireguard-tunnel-and-agent-verification.png)

To test detection, I made eight SSH logins on the VM with users that don't exist. Each one raised rule 5710, and Wazuh grouped them into rule 5712 (level 10, MITRE T1110 Brute Force). The alerts reached the manager at home one to two seconds after the log lines were written in Azure.

![Brute force alerts from the Azure VM](screenshots/wazuh-azure-bruteforce-alerts.png)

![Azure agent in Wazuh](screenshots/wazuh-azure-agent-overview.png)

The agent page also gives part 3 a baseline: the CIS Ubuntu 24.04 benchmark scores 50%, and vulnerability detection reports 8 critical and 207 high findings, most of them in the `linux-azure` kernel package.

## Part 2b: securing the home side

The Azure VM reports to the Wazuh server at home, so that server has to be protected from the rest of the lab. Part 2 turned up old firewall rules on the wrong tabs and lab machines with addresses on the SIEM's network. Before moving on to part 3, I tested the isolation and fixed what failed.

| Problem | Fix | Why |
|---|---|---|
| A leftover VPN rule gave the Windows zone access to everything | Replaced with rules for what Windows needs | Rules follow interface IDs, and the migration reused this one |
| "Web to any" rules included the Wazuh dashboard | Agent ports allowed, the rest of management blocked | An attacker in the lab should not reach the logs and alerts |
| Kali and Ubuntu also had a management address | Removed it on both machines | Their traffic went around pfSense, so no rule could stop it |
| The Suricata capture interface had an address | Capture interface now has none | It only needs to listen |
| Lab zones could reach my home router and the pfSense login page | Blocked in all three zones | Attack traffic stays inside the lab |

The clearest proof is the same request to the Wazuh dashboard before and after. It answered with 302 at first, and now it times out while the agent port stays open:

![Ubuntu and Kali before and after](screenshots/home-lab-dual-homed-hosts-before-after.png)

Then I ran an SSH brute force from Kali to check that detection still works. Suricata raised the alert, and Wazuh blocked Kali after five failed logins:

![Attack detected and blocked](screenshots/home-lab-attack-test-detected-and-blocked.png)

Windows 11 also reports to Wazuh now. The full write-up, with each fix, the tools used and why, and all the screenshots, is in the infrastructure repo: [Segmentation Review](https://github.com/sonmez-ozan/soc-lab-infrastructure/blob/main/docs/07-segmentation-review.md).

More screenshots are in [`screenshots/`](screenshots), my working notes are in [`notes/`](notes), and the tunnel config with placeholder keys is in [`wireguard/`](wireguard).

## Repo structure

```
azure-hybrid-soc/
├── iac/          Bicep templates
├── wazuh/        Azure module config and custom rules
├── wireguard/    tunnel configs (example files only, no keys)
├── attacks/      test and attack scripts
├── notes/        my notes from working in the portal
├── diagrams/
└── screenshots/
```

## Related

- Project 1: [soc-lab-infrastructure](https://github.com/sonmez-ozan/soc-lab-infrastructure)
- Project 2: [soc-lab-wazuh](https://github.com/sonmez-ozan/soc-lab-wazuh)
- Project 3: [soc-lab-suricata](https://github.com/sonmez-ozan/soc-lab-suricata)
