# Scenario glossary

| If the scenario says | It points to |
|---|---|
| moving to Azure, what to prepare for | CapEx to OpEx, consumption pricing |
| fewest administrative steps across every subscription | Management Group |
| logical container for resources within one subscription | Resource Group |
| billing and access boundary | Subscription |
| top-level container in the hierarchy | Management Group |
| who can perform an action | RBAC |
| what is allowed to exist or how it must be configured | Azure Policy |
| survive a single datacenter failing, same region | Availability Zones / ZRS |
| survive a whole region failing | Region pair / GRS or better |
| read the backup copy without waiting for failover | RA-GRS / RA-GZRS |
| route by URL path or host header, needs a WAF | Application Gateway |
| route by IP and port only | Load Balancer |
| route users via DNS to the best regional endpoint | Traffic Manager |
| private dedicated connection, not over the internet | ExpressRoute |
| encrypted tunnel over the public internet | VPN Gateway |
| pay only when code runs, event-triggered | Functions |
| full Kubernetes orchestration | AKS |
| run a single container quickly | Container Instances |
| managed web app hosting, no OS management | App Service |
| large-scale parallel compute jobs | Batch |
| replace an on-prem file server, SMB | Azure Files |
| decouple app components with messages | Queue Storage |
| migrate SQL Server with minimal changes | SQL Managed Instance |
| globally distributed, flexible schema | Cosmos DB |
| prevent accidental deletion, even by Owners | Resource lock |
| estimate cost before building | Pricing Calculator |
| compare on-prem cost to Azure | TCO Calculator |
