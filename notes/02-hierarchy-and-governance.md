# Hierarchy and governance

- Order top to bottom: **Management Group → Subscription → Resource Group → Resource.** Virtual Network is a networking resource, not part of this hierarchy.
- **Subscription:** billing and access boundary; every resource belongs to exactly one.
- **Resource group:** logical container in one subscription; deleting it deletes everything in it; a resource belongs to only one.
- **Management group:** apply Policy or RBAC once for many subscriptions.
- **RBAC vs Policy:** RBAC = who can do what. Policy = what is allowed to exist and how it must be configured, regardless of who. Both inherit top-down.
- **Resource locks:** CanNotDelete or ReadOnly; block even Owners until the lock is removed.
- **Tags:** name/value labels for cost tracking and organization; not inherited by default.

## From the portal

(add what you saw)
