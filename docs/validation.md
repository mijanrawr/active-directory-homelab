# Validation and evidence

## Test matrix

Results below are taken from notes and selected real screenshots, not freshly executed tests. A dash means the corresponding result is not independently established by this curated evidence.

| Test session | Own drive visible | Own share opens | Other department denied |
| --- | --- | --- | --- |
| IT | Observed I: | Recorded pass | HR and Finance observed denied |
| HR | Observed H: | Recorded pass | Notes record IT and Finance checks; detailed results not reproduced here |
| Finance | Observed F: | Not confirmed | Not confirmed |

## Curated screenshot gallery

### Department mappings

| IT | HR | Finance |
| --- | --- | --- |
| ![IT mapped drive](../assets/screenshots/it-drive.png) | ![HR mapped drive](../assets/screenshots/hr-drive.png) | ![Finance mapped drive](../assets/screenshots/finance-drive.png) |

Captured separately under the respective lab test sessions. The crops show the network location, not the signed-in user identity.

### Negative authorization test

![HR share denied](../assets/screenshots/hr-access-denied.png)

![Finance share denied](../assets/screenshots/finance-access-denied.png)

The IT test session received access-denied dialogs when attempting to open the other two departmental shares. This demonstrates the effective access outcome, not which individual share or NTFS ACE caused denial.

### Department user policy

![Command Prompt disabled by administrator](../assets/screenshots/hr-policy-block.png)

The HR test session showed the Command Prompt restriction. This is a policy demonstration, not a comprehensive endpoint security control.

## Additional verification needed

- Collect sanitized effective policy results for account and lockout settings.
- Verify Finance own-share access and cross-department denial cases under Finance identity.
- Validate the help-desk delegation using a fresh non-admin session, confirming narrowly scoped permitted operations and out-of-scope denial.
- Record audit and recovery results before describing the environment as hardened.

## Evidence handling

Original screenshots remain in the source notes. Published images are selected crops re-encoded to PNG, omitting desktop/taskbar, router or browser management details, account identities, unneeded application content and metadata. No content has been synthesized. The README and docs use role labels for test accounts.
