# Storage and databases

- **Blob:** objects and unstructured data. Tiers: Hot (frequent), Cool (30 days min), Cold (90 days), Archive (180 days, offline, hours to rehydrate).
- **Files:** SMB/NFS file shares; replaces or supplements an on-prem file server.
- **Queue:** small messages to decouple app components.
- **Table:** NoSQL key/attribute data.
- **Disks:** managed disks for VMs.
- **Redundancy:** LRS (3 copies, one datacenter), ZRS (across zones, one region), GRS (LRS plus a copy in the paired region), RA-GRS (GRS and you can read the secondary), GZRS / RA-GZRS (ZRS plus paired region).
- **Migration:** AzCopy (command line), Storage Explorer (GUI), Azure File Sync (sync on-prem file servers), Azure Migrate (assess and move servers), Data Box (ship physical drives for huge data).
- **Databases:** SQL Database (managed relational), SQL Managed Instance (move an existing SQL Server with minimal changes), Cosmos DB (global, low latency, flexible schema), Database for MySQL/PostgreSQL (managed open source).

## From the portal

(add what you saw)
