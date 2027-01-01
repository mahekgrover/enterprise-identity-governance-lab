# Enterprise Identity Governance & Access Recertification Lab

## Project overview

This hands-on portfolio project builds on my Microsoft Entra ID IAM lab for a fictional organization, Northstar Financial Services. It evaluates selected identity governance controls using live directory configuration and audit evidence, supplemented by hypothetical governance scenarios.

**Assessment date:** December 30, 2026

## Objectives

- Reconcile user identities, account status, group membership, application assignments and selected administrative roles.
- Perform a simulated access recertification campaign using least-privilege and business-need criteria.
- Identify segregation of duties (SoD) conflicts using a proposed incompatibility matrix.
- Assess privileged role exposure and design proposed just-in-time access controls.
- Validate historical mover and leaver remediation using audit logs and current configuration.
- Document risks, recommended treatments, control owners and evidence references.

## Assessment results

### Observed lab configuration

| Metric | Result |
|---|---:|
| Directory identities | 5 |
| Enabled accounts | 4 |
| Disabled accounts | 1 |
| Departmental security groups | 3 |
| Direct group memberships | 3 |
| Northstar Finance Portal direct assignments | 1 |
| Global Administrator assignments (selected role) | 1 |
| Password Administrator assignments (selected role) | 0 |

The current baseline corroborated Emma Wilson's transfer from Finance to HR and Alex Morgan's offboarding. Historical audit events showed successful account and entitlement changes.

### Simulated governance exercises

| Exercise | Result |
|---|---:|
| Access recertification cases | 6 |
| Approve | 2 |
| Revoke | 3 |
| Escalate | 1 |
| Review decisions recorded | 100% |
| SoD scenarios | 4 |
| SoD conflicts | 3 |
| SoD non-conflicting cases | 1 |

These are hypothetical assessment decisions, not production access findings or actual business-owner approvals.

## Risk assessment and recommendations

The assessment workbook distinguishes two observed environment limitations from seven simulated risk entries. Proposed actions include independent access certification, removal of obsolete entitlements, separation of incompatible duties, and eligible time-limited privileged access with MFA, justification and independent approval.

## Deliverables

- [Identity Governance Assessment Report](Project_02_Identity_Governance_Assessment_Report.pdf) — executive summary, review methodology, findings, risks, remediation validation and action plan.
- [Access Recertification Workbook](Project_02_Access_Recertification_Workbook.xlsx) — eight worksheets covering the baseline, recertification decisions, SoD assessment, privileged access, risk register, remediation, evidence index and dashboard.
- [Evidence folder](evidence/) — redacted lab screenshots referenced in the workbook.

## Tools and skills

Microsoft Entra ID, Azure portal, Microsoft Excel, identity governance and administration (IGA), access recertification, least privilege, segregation of duties, privileged access management, joiner-mover-leaver controls, technology risk assessment and audit evidence validation.

## Scope and limitations

This is an independent lab with fictional employees and a simulated enterprise application. Native Access Reviews returned an access error and the PIM operational dashboard did not load; the lab showed a governance prerequisite licensing warning. The access review campaign, SoD tests and PIM control recommendations are simulated or proposed rather than implemented native governance controls.

The configuration review was limited to the listed assignments and selected roles. Application sign-in, full session termination, and full tenant-wide privilege inventory were not independently tested. Raw inventory exports and real tenant/account identifiers are excluded from public evidence.

