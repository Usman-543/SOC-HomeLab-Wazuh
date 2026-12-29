# Vulnerability prioritization and evidence

Recorded snapshot: 9 Critical, 463 High, 139 Medium, 5 Low (616 total). See [dashboard](../Screenshots/02-Vulnerability-Dashboard.png).

## Analyst workflow

1. Confirm inventory currency and affected software/version.
2. Review Critical and High findings for asset exposure, exploitability and business impact.
3. Prioritize remediation, record recommended actions, owners and verification steps.
4. Apply changes only to the authorized lab after a backup; rescan and compare before/after inventory.
5. Document remaining risk and escalation decision.

No specific vulnerability remediation or rescan outcome was supplied. Do not mark these findings as fixed until evidence is recorded.

## Sample observation

The dashboard records file integrity monitoring events ([capture](../Screenshots/07-FIM-Events.png)). Read the affected path, timestamp, change category, user context and authorized-change record before determining an incident classification. This is not a confirmed malicious incident.
