# Windows Server maintenance and recovery

**Status** — Planned for the isolated ad.brewhouse.test environment. The existing lockout case is a guided simulation.

| Exercise | Baseline and change | Acceptance test |
|---|---|---|
| AD-01 · Domain health | Record DNS settings and domain controller discovery from a joined test client | A new test user signs in and opens an authorized share |
| AD-02 · Patch rehearsal | Record build, update history, service health and a tested recovery path before applying a selected update in the lab | Confirm installed update and repeat DNS, sign-in, share and policy checks after restart |
| AD-03 · Object recovery | Confirm AD Recycle Bin availability and record a disposable user's group memberships before deletion | Restore the object, compare its SID and memberships and retest access |
| AD-04 · Access troubleshooting | Compare two fictional users with different group memberships | Explain the effective access difference and verify both permitted and denied actions |

## AD-01 · Evidence record

| Proposed command | Execution point | Evidence sought | Result |
|---|---|---|---|
| `Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.ad.brewhouse.test` | Client PowerShell | Domain controller service records | Pending |
| `nltest /dsgetdc:ad.brewhouse.test` | Client command prompt | A discoverable controller for the intended domain | Pending |
| `dcdiag /test:DNS` | Elevated domain controller console | DNS diagnostic results and any failed tests | Pending |
| `gpresult /r` | Signed-in test user's session | Applied policies for comparison with intended scope | Pending |

A successful lookup alone does not prove a user can authenticate. The final check records a fresh sign-in and the outcome of opening a test file.

Each record includes date, lab role, expected outcome, actual output, rollback trigger, recovery action, client retest and unresolved issues. Object recovery and full domain recovery are separate exercises. Only fictional identities and sanitized evidence belong here.
