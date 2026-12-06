# Project roadmap

Status reflects the source roadmap and session records reviewed through November 2026. A completed milestone means the core exercise was documented, not that the environment meets production standards.

| Phase | Milestone | Status |
| --- | --- | --- |
| 1 | Proxmox and infrastructure | Complete |
| 2 | Domain controller and DNS | Complete |
| 3 | Directory structure, users and groups | Complete |
| 4 | Domain client and DNS troubleshooting | Complete |
| 5 | Authentication and authorization | Complete |
| 6 | Group Policy | Complete |
| 7 | Enterprise-style improvements | In progress |
| 8 | Routine AD administration | Planned |
| 9 | Defensive AD security and auditing | Planned |
| 10 | Final lab review and portfolio | In progress (documentation curated; final review pending) |

## Phase 7 breakdown

- [x] Workstation OU organization
- [x] Separate group and user structure
- [ ] Account policy configuration and effective-policy validation (work documented; independent verification outstanding)
- [ ] Account lockout and recovery validation
- [x] Departmental drive mapping configuration and observed mappings
- [x] Department-specific HR user policy observation
- [ ] Least-privilege help-desk delegation: configured and ACL inspected; functional scope tests pending

## Next validation gates

1. Confirm effective account policy and recovery behavior using designated test accounts; document results without recording secrets.
2. Verify delegated help-desk permissions with a nonadministrative test identity: confirm permitted operations in scope and denials outside scope.
3. Exercise routine user lifecycle, group management and recovery tasks; record expected versus actual results.
4. Review authentication logging, audit settings, baseline hardening and network segmentation. Record findings and remediation; do not claim these are already implemented.
5. Review repository contents and evidence before any public publication.
