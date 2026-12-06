# Architecture and design

## Infrastructure

| Component | Recorded configuration |
| --- | --- |
| Host | Lenovo ThinkCentre M920s, Intel Core i7-8700, 16 GB-class RAM |
| Hypervisor | Proxmox VE 9.2.2 at initial deployment |
| Primary storage | 256 GB NVMe: hypervisor and VM disks |
| Secondary storage | 1 TB HDD: installation media and additional storage |
| DC01 | Windows Server 2025 Standard Evaluation (Desktop Experience), 2 vCPU, 64 GiB VM disk |
| CLIENT01 | Windows 11 domain-joined virtual workstation |
| Networking | Physical Ethernet, bridged VM connectivity using `vmbr0` |
| Directory | Single forest/domain with AD-integrated DNS |

Actual network addresses, MAC addresses and router management details have been intentionally omitted. This is a home-network lab, not a segmented enterprise environment.

## Logical directory

![Logical directory: lab domain with user, group, computer and server OUs; departmental users, role groups and workstation; scoped HR delegation pending validation](../assets/diagrams/logical-directory.svg)

The diagram is a simplified logical view of recorded OUs; built-in containers and administrative objects are omitted. The help-desk delegation is configured but not yet functionally validated.

## Access model

![Access model: department group membership determines targeted drive mapping and effective share and NTFS permissions independently](../assets/diagrams/access-model.svg)

Grouping users by department simplifies access administration. OU linkage scopes policies; group membership targets preferences and permissions. These mechanisms have distinct jobs. The DC hosts file shares in this resource-constrained lab; a dedicated file server would be preferable in production.

## Limitations and future design

Single physical host, single domain controller and home-network bridge represent availability and isolation limitations. Backup/restore, segmentation, separate file services, monitoring and hardened administrative workstations are future improvements, not implemented claims.
