# Governance and policy notes

My notes from setting up the subscription structure for this project.

## Structure

- Tenant Root Group (management group) → Azure for Students (subscription) → `rg-hybrid-soc` (resource group).
- The Tenant Root Group exists even with no custom management groups. Anything assigned there would apply to every subscription under it.
- On the resource group, my Owner role shows as inherited from the subscription. Roles and policies flow down; nothing needed to be assigned again at resource group level.

## Policy

- Azure for Students already had "Allowed resource deployment regions" at subscription level: West US 2, West US 3, South Central US, Mexico Central, Canada Central. Its "Assigned by" field is an ID, not a person, so it came with the subscription. Mine shows my account.
- I assigned the built-in "Allowed locations" to `rg-hybrid-soc` with only East US first. With the subscription policy on top, no region could pass both. Recreated the resource group in Canada Central and assigned the policy again with Canada Central only. In part 2 I changed it to West US 2, because Canada Central had no VM sizes for this subscription (see [network-and-tunnel.md](network-and-tunnel.md)).
- Tests, storage account in `rg-hybrid-soc`:
  - West US 2: denied, `RequestDisallowedByPolicy`, naming my assignment.
  - East US: rejected at the Region field, from the subscription policy.
- New assignments showed "Not started" on the Compliance page until the first scan. Enforcement started before compliance status updated.
- A resource group in East US was created without error. "Allowed locations" doesn't evaluate resource groups; "Allowed locations for resource groups" is the separate built-in for that.
- Nothing forces tags yet. The test resource group had none. A "Require a tag on resources" policy would close that.

## Access

- Two Owner assignments for my own account at subscription scope. Worth an access review later.

## Defender for Cloud

- "ASC Default" initiative is assigned to the subscription automatically: 20 of 218 policies non-compliant at the start.
