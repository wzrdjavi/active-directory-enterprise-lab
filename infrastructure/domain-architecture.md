# Domain Architecture Specification

**Status:** Proposed lab design; deployment pending.

| Component | Role | Proposed address |
|---|---|---|
| BH-DC01 | AD DS and DNS | 10.10.10.10 |
| BH-FS01 | File services | 10.10.10.20 |
| BH-WS01 | Windows 11 Pro client | Planned |
| BH-WS02 | Shared Windows client | Planned |

Domain: ad.brewhouse.test. NetBIOS name: BREWHOUSE.

The identity lab is an isolated environment distinct from the BrewHouse Packet Tracer branch addressing plan. Integration would require a revised addressing and routing design.

## Security design

Separate administrative identities, role-based security groups, least privilege, controlled Group Policy changes, authentication auditing and sanitized evidence retention.

## Validation criteria

Domain DNS resolution, successful domain join, authorized authentication, group-based resource access, policy application and recovery from controlled authentication faults.
