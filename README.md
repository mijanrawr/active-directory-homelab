# Active Directory HomeLab

An evidence-led Windows infrastructure and identity administration project built on a physical Proxmox host. The lab simulates three business departments to practice domain deployment, centralized policy, access control and systematic troubleshooting.

**Status:** Core environment operational (phases 1–6); enterprise administration improvements in progress. | **Scope:** Personal learning environment, not a production deployment.

## What I built

- Deployed Proxmox VE on a Lenovo ThinkCentre M920s and provisioned Windows Server 2025 and Windows 11 virtual machines.
- Configured AD DS and DNS in a single forest and joined a Windows client to the domain.
- Designed departmental organizational units and role-based security groups for IT, HR and Finance.
- Tested authentication and authorization independently, including successful departmental access and cross-department access denials.
- Applied and verified Group Policy; configured department-specific mapped drives using group targeting.
- Began implementing least-privilege help-desk delegation at OU scope; review and functional tests remain pending.

## Architecture

```mermaid
flowchart TD
    R[Home network / router] --> H[ThinkCentre M920s - Proxmox VE]
    H --> B[Virtual bridge vmbr0]
    B --> D[DC01 - Windows Server 2025]
    B --> C[CLIENT01 - Windows 11]
    C -->|DNS, domain sign-in, policy, SMB| D
    D --> A[AD DS and DNS]
    D --> S[Departmental shares]
```

The VMs use a shared bridge on the home network. This is not a claim of network isolation or production resilience. See [architecture and design decisions](docs/architecture.md).

## Demonstrated results

| Control | Observed result |
| --- | --- |
| Domain membership | Windows 11 joined the AD domain; domain user sign-in confirmed |
| Department permissions | IT test user allowed IT access and denied HR and Finance access |
| Central policy | User and computer GPO processing checked using policy-result tools |
| Drive mapping | IT, HR and Finance mapped drives visible under their respective test sessions |
| Department restriction | HR test session showed Command Prompt disabled by policy |
| Delegated administration | OU security entry present; positive and negative reset tests pending |

![HR share access denied from an IT test session](assets/screenshots/hr-access-denied.png)

*Observed access denial in the lab. A drive mapping is not an authorization boundary; share and filesystem permissions enforce access.*

## Explore the project

| Document | Contents |
| --- | --- |
| [Roadmap](ROADMAP.md) | Milestones, completion criteria and remaining work |
| [Architecture](docs/architecture.md) | Virtualization, network and directory structure |
| [Implementation](docs/implementation.md) | Build decisions and administration workflow |
| [Validation & evidence](docs/validation.md) | Observed outcomes, screenshots and outstanding tests |
| [Troubleshooting](docs/troubleshooting.md) | Four real issues and lessons learned |

## Privacy and scope

Only curated lab evidence is included. Raw notes, full desktop captures, credentials, host and router addresses, hardware identifiers, personal information, installation images and virtual disks are excluded. Screenshots are cropped from real lab captures, not reconstructed. Account names are described by role. The documentation is a snapshot of recorded work rather than a live environment audit.
