# Implementation notes

## Virtualization and storage

The initial September sessions established wired connectivity, confirmed host resources, configured the appropriate Proxmox update repository for the lab, prepared secondary storage, and reviewed the router DHCP scope to avoid address conflicts. Windows installation media and VirtIO drivers were attached to the virtual machines. Windows Server was installed using VirtIO SCSI storage, with the QEMU Guest Agent and network drivers added for management and connectivity.

![Windows Server installer recognizing the virtual disk](../assets/screenshots/server-disk-detected.png)

*64 GiB virtual disk detected after installing the appropriate storage driver.*

## AD DS and client onboarding

DC01 was renamed, assigned stable network settings, and promoted to a domain controller with AD DS and DNS. The directory's DNS zones and service records were checked. CLIENT01 was installed with Windows 11, configured to use the domain's DNS service, joined to the domain and checked using a domain-account sign-in.

## Identity and resource administration

Department OUs organize users while security groups represent role membership. Departmental shares use group-based permissions rather than individual user exceptions. Authentication was checked with `whoami`; group membership with `whoami /groups`. The recorded access test confirmed IT access for the IT account and denial to HR and Finance.

## Group Policy

The lab explored user and computer policy separately, linked policies to the appropriate OUs and verified processing using `gpupdate` and `gpresult`. The department drive-map GPO was linked to the parent user OU with item-level targeting based on the signed-in user's security group.

| Department | Drive | Target |
| --- | --- | --- |
| IT | I: | IT security group |
| HR | H: | HR security group |
| Finance | F: | Finance security group |

All three mappings were observed. Mapping visibility is separate from authorization. The account must still have effective share and NTFS permissions to access the files.

## Least privilege (in progress)

The lab introduced a dedicated help-desk security group with narrowly scoped delegation on the HR OU rather than granting domain-wide administrator membership. The OU security tab showed the group's entry. Further tests must establish which operations are permitted or denied before considering this milestone complete.

See [validation](validation.md) for the scope of recorded results and [roadmap](../ROADMAP.md) for remaining work.
