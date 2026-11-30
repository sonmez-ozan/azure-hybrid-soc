# azure-hybrid-soc

Project 4 of my home SOC lab: extending the on-prem Wazuh SIEM from [soc-lab-wazuh](https://github.com/sonmez-ozan/soc-lab-wazuh) into Azure.

The goal: an Azure VM reports back to the Wazuh server at home over a WireGuard tunnel, Wazuh also pulls Azure Activity Logs, Entra ID sign-in logs and network flow logs, and I compare what it catches against Microsoft Defender for Cloud.

## Status

| Part | What | Status |
|---|---|---|
| 1 | Subscription structure, resource group, Azure Policy | Done |
| 2 | VNet, NSG, VM, WireGuard tunnel, Wazuh agent | Next |
| 3 | Defender for Cloud, Log Analytics, flow logs | Planned |
| 4 | Wazuh Azure module, attack simulation, detections | Planned |
| 5 | Bicep, cost guardrails, write-up | Planned |

## Part 1: governance and policy

Everything for this project lives in one resource group, `rg-hybrid-soc` (Canada Central, tagged `project=hybrid-soc` and `owner=ozan`), with an Azure Policy assignment that only allows resources in Canada Central.

**What I found**

- **My subscription already had a location policy I didn't create.** Azure for Students assigns "Allowed resource deployment regions" at subscription level, limiting deployments to five regions. My first resource group policy allowed only East US, which isn't on that list. Policies stack top-down and a resource has to pass all of them, so the combination allowed nothing. I moved the lab to Canada Central, the closest allowed region to my home lab, which also matters for the tunnel later.

  ![Subscription region policy](screenshots/policy-subscription-allowed-regions.png)

- **Both layers enforce independently.** West US 2 is allowed by the subscription but was denied by my resource group policy. East US was rejected by the subscription policy before my policy was even checked.

  ![West US 2 denied by my resource group policy](screenshots/policy-deny-westus2-rg-policy.png)

- **The location policy doesn't cover resource groups.** A test resource group in East US was created without any error. The built-in "Allowed locations" policy skips resource groups; there is a separate "Allowed locations for resource groups" policy for that. A resource group only stores metadata, but it's an easy gap to miss.

  ![Resource group created outside the allowed regions](screenshots/policy-rg-location-not-enforced.png)

- **My account has two Owner role assignments on the subscription,** both from the Azure for Students setup. Not a problem here, but the kind of duplicate an access review should catch. I'll come back to it in the identity project.

- **Defender for Cloud's baseline was already assigned.** The "ASC Default" initiative shows 20 of 218 policies non-compliant before I built anything. That's the starting point for part 3.

More screenshots are in [`screenshots/`](screenshots) and my working notes are in [`notes/`](notes).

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
