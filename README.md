# azure-hybrid-soc

Project 4 of my home SOC lab: extending the on-prem Wazuh SIEM from [soc-lab-wazuh](https://github.com/sonmez-ozan/soc-lab-wazuh) into Azure.

An Azure VM reports back to the Wazuh server at home over a WireGuard tunnel. Wazuh also pulls Azure Activity Logs, Entra ID sign-in logs, and network flow logs, and I compare what it catches against Microsoft Defender for Cloud. Along the way I cover the Azure fundamentals hands-on and keep notes in [`notes/`](notes).

## Status

| Session | What | Status |
|---|---|---|
| 1 | Account, governance structure, cloud concepts | In progress |
| 2 | VNet, NSG, VM, WireGuard tunnel, Wazuh agent | Planned |
| 3 | Defender for Cloud, Log Analytics, flow logs, storage | Planned |
| 4 | Wazuh Azure module, attack simulation, detections | Planned |
| 5 | Bicep, cost guardrails, cleanup, write-up | Planned |

## Repo structure

```
azure-hybrid-soc/
├── iac/          Bicep templates
├── wazuh/        Azure module config and custom rules
├── wireguard/    tunnel configs (example files only, no keys)
├── attacks/      test and attack scripts
├── notes/        Azure fundamentals notes
├── diagrams/
└── screenshots/  named sessionN-topic.png
```

## Related

- Project 1: [soc-lab-infrastructure](https://github.com/sonmez-ozan/soc-lab-infrastructure)
- Project 2: [soc-lab-wazuh](https://github.com/sonmez-ozan/soc-lab-wazuh)
- Project 3: [soc-lab-suricata](https://github.com/sonmez-ozan/soc-lab-suricata)
