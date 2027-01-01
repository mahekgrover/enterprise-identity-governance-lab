# Enterprise Identity Governance & Access Recertification Lab

## Project Overview

A hands-on Identity Governance and Administration (IGA)
assessment conducted in an independent Microsoft Entra ID
lab for a fictional organization, Northstar Financial Services.

This project builds upon my Enterprise IAM Lab and focuses on
access recertification, segregation of duties, privileged
access governance, technology risk assessment, and audit
evidence validation.

## Lab Environment

- Microsoft Azure
- Microsoft Entra ID Free
- 4 fictional employee identities and 1 lab administrator
- 3 departmental security groups
- 1 simulated enterprise application
- System-generated audit logs

## Skills Demonstrated

- Identity Governance and Administration (IGA)
- Access recertification and review
- Segregation of Duties (SoD)
- Privileged Access Management (PAM)
- Least privilege assessment
- Role-Based Access Control (RBAC)
- Joiner-Mover-Leaver lifecycle governance
- Technology risk assessment
- Control testing and remediation validation
- Audit evidence collection
- Governance reporting and dashboards

## Project Methodology

1. Identity and access inventory assessment
2. Security group and application access validation
3. Simulated access recertification
4. Segregation of duties conflict assessment
5. Privileged role and permission analysis
6. Historical remediation and audit evidence validation
7. Risk reporting and governance recommendations

## Assessment Results

### Live Environment

| Metric | Result |
|---|---:|
| Directory identities | 5 |
| Enabled accounts | 4 |
| Disabled accounts | 1 |
| Security groups | 3 |
| Simulated enterprise applications | 1 |
| Global Administrator assignments | 1 |
| Password Administrator assignments | 0 |
| Evidence screenshots | 19 |

### Simulated Governance Assessment

| Metric | Result |
|---|---:|
| Access recertification decisions | 6 |
| Approve | 2 |
| Revoke | 3 |
| Escalate | 1 |
| SoD scenarios assessed | 4 |
| SoD conflicts identified | 3 |
| No conflict | 1 |

## Remediation Validation

Historical Microsoft Entra ID audit logs were reviewed
to validate:

- Terminated employee account disablement
- Administrative role removal
- Security group membership removal
- Enterprise application access removal
- Departmental access changes

## Project Deliverables

- [Identity Governance Assessment Report](Project_02_Identity_Governance_Assessment_Report.pdf)
- [Access Recertification Workbook and Dashboard](Project_02_Access_Recertification_Workbook.xlsx)
- [Supporting Audit Evidence](evidence/README.md)

## Scope and Limitations

The assessment was conducted using Microsoft Entra ID Free.

Native Access Reviews and Privileged Identity Management
functionality could not be operationally validated in this
environment.

Access recertification decisions, segregation of duties
scenarios, and proposed privileged access controls were
simulated and documented separately from live observations.

## Privacy and Confidentiality

All employee identities are fictional. Sensitive
environment-specific identifiers and personal account
information have been redacted from the supporting evidence.

## Related Project

[Project 1 - Enterprise IAM Lab](https://github.com/mahekgrover/enterprise-iam-entra-id-lab)