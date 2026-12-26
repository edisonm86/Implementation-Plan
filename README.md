# Cybersecurity implementation plan

Part 2 of 3 of my capstone for CSIA 485 at University of Maryland Global Campus. Previous: [Strategy and plan of action](https://github.com/edisonm86/Cybersecurity-Strategy-Plan-of-Action) · Next: [Board presentation](https://github.com/edisonm86/Summary-Presentation)

**[Read the full report (PDF, 23 pages)](Implementation%20Plan.pdf)**

Part 1 set the security strategy for PBI Financial Services (PBI-FS), a fictional subsidiary formed after its parent company bought a bankrupt bank. This part works out how to build it: which controls, in what order, and at what cost.

## Scope

The plan covers the island call center and transaction processing: network, servers, staff training, monitoring, and backups. It leaves out the parent company's mainland systems, the bank systems that were seized and later returned by authorities, and customers' own devices.

## Controls

**Baseline:** firewalls, IDS/IPS, MFA for privileged accounts, SIEM, EDR, encryption at rest and in transit, and least-privilege, role-based access.

**Compensatory:** security policies and awareness training, badge access, threat hunting, patch management, and security requirements in vendor contracts.

Controls draw on NIST CSF v1.1, NIST SP 800-53 Rev. 5, CIS Controls v8.1, and ISO/IEC 27001 and 27002.

## Rollout

The plan follows the Vee life cycle model in seven phases:

| Phase | Work |
|---|---|
| Planning | Scope, risk appetite, compliance mapping |
| Requirements | Trace each requirement to a standard or legal obligation |
| Design | Network segmentation and security architecture |
| Development | Build the network, systems, and security tools |
| Testing | Vulnerability scans, penetration tests, interoperability tests, compliance audits |
| Deployment | Move call center and transaction systems into production |
| Maintenance | Patching, monitoring, incident response |

## First-year budget

| Item | Estimate |
|---|---|
| Personnel | $521,000 |
| Technology | $370,000 |
| Training and consulting | $98,000 |
| Contingency | $100,000 |
| **Total** | **about $1.09 million** |

After the first year, running costs are estimated at $300,000 to $400,000 a year. The report lists the salary and pricing sources behind these figures.

## Target architecture

Public-facing services sit in a dual-firewall DMZ, and internal zones separate the call center, admin systems, data storage, and management interfaces. Remote access requires VPN and MFA. The full diagram is near the end of the report.

---

Edison Maniwang · [LinkedIn](https://www.linkedin.com/in/edisonmaniwang)

*Academic project. The companies and scenario are fictional.*
