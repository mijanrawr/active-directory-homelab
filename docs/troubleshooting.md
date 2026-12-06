# Troubleshooting case studies

These cases are summarized from the actual session notes. Network identifiers and account names are omitted.

## 1. Proxmox package updates rejected

**Symptom:** Package database update errors appeared during initial setup. The host also had enterprise repositories enabled despite no paid subscription.

**Investigation:** Reviewed network connectivity and repository configuration separately. Enterprise feeds required a valid subscription; the lab did not use a Ceph cluster.

**Resolution:** Configured the appropriate no-subscription repository for the lab and reviewed unused enterprise feed settings. The next session marked repository and package-update work complete.

**Lesson:** Distinguish connectivity failures from repository entitlement failures; verify the configured source before treating an update error as a package defect.

## 2. Windows Server installer could not see the disk

**Symptom:** The installer showed an empty disk list although a 64 GiB virtual disk was provisioned.

**Root cause:** Windows Setup did not have the VirtIO SCSI storage driver required for the virtual controller.

**Resolution:** Attached the VirtIO installation media and loaded the architecture- and OS-appropriate storage driver. The 64 GiB disk became visible and installation continued.

**Evidence:** [Detected virtual disk](../assets/screenshots/server-disk-detected.png).

**Lesson:** Confirm the virtual hardware and driver layer before recreating a disk or changing storage unnecessarily.

## 3. Client could reach the controller but domain DNS lookups failed

**Symptom:** CLIENT01 reached DC01 over the network, but ordinary DNS lookups used a router-provided IPv6 resolver that did not know the AD domain.

**Investigation:** Compared the configured IPv4 and IPv6 DNS servers, tested the domain controller's DNS directly, and checked domain service discovery. This distinguished a DNS resolver-selection problem from a basic connectivity failure.

**Resolution:** Configured the client to use the domain DNS service consistently instead of disabling IPv6 indiscriminately. Confirmed domain name resolution and directory service connectivity; the client subsequently joined the domain.

**Lesson:** Successful ping is not evidence that AD DNS discovery works. Check DNS across both address families and validate the actual service path.

## 4. DHCP conflict risk for a statically addressed host

**Symptom:** The router DHCP pool included the static address chosen for the Proxmox management interface.

**Investigation:** Compared the scope with the static addressing plan and checked the router's reservation functionality.

**Resolution:** Recorded a DHCP binding for the host to avoid accidental address reuse. The network configuration was then marked complete in the session log.

**Lesson:** Coordinate static addresses with DHCP reservations or excluded ranges before deploying dependent services. A reservation should be verified against the actual DHCP server behavior.
