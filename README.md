# Active Directory Enterprise Lab

**Windows Server | Active Directory Domain Services | Identity management | PowerShell**

I am developing a controlled enterprise identity infrastructure portfolio to demonstrate domain administration, authentication troubleshooting, access control and operational security.

## Architecture scope

The planned environment uses the fictional domain ad.brewhouse.test, a Windows Server domain controller, a file server and Windows client workstations. The design separates administrative and standard user access and incorporates DNS, organizational units, security groups and Group Policy.

## Incident analysis

| Case | Status |
|---|---|
| [INC-001 — Recurring account lockout](incident-reports/INC-001-account-lockout.md) | Guided simulation resolved; lab reproduction pending |

## Administration scope

User and group lifecycle management, domain joins, Group Policy, NTFS and share permissions, authentication event analysis, PowerShell administration and recovery.

[Architecture specification](infrastructure/domain-architecture.md) · [Engineering roadmap](ROADMAP.md) · [Enterprise troubleshooting portfolio](https://github.com/wzrdjavi/enterprise-it-troubleshooting)

## Project status

Architecture and scenario documentation are available. Physical or virtual Windows Server deployment and independent verification remain planned. All incident data is fictional and no employer infrastructure is represented.

## Windows Server operations

[Maintenance and recovery labs](infrastructure/maintenance-and-recovery.md) cover planned domain health checks, patch validation, object recovery and access testing.

## Engineering documentation

[Technical documentation standard](DOCUMENTATION-STANDARD.md) — investigation methodology, command provenance, engineering decisions and verification evidence.

## Author

Javier Guevara
