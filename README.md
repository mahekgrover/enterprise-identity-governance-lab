# Evidence index — Identity Governance & Access Recertification Lab

These screenshots document the independent Microsoft Entra ID lab for the fictional organization Northstar Financial Services. The assessment was performed on December 30, 2026; the historical remediation events shown in evidence 17 and 18 occurred on December 29, 2026.

All 19 screenshots are publication copies. Where applicable, permanent opaque boxes conceal account names belonging to the real lab administrator, user principal names and domains, object IDs, role template IDs, session IDs and audit actor/target identifiers. The original screenshot pixels outside those boxes have been preserved. Unredacted source files and raw inventory exports are not included.

## Evidence register

| Ref | Screenshot | What it demonstrates |
|---|---|---|
| 01 | [Identity Governance baseline](01_Identity_Governance_Baseline.png) | Governance dashboard and prerequisite licensing warning. |
| 02 | [Access Reviews access denied](02_Access_Reviews_Access_Denied.png) | Native Access Reviews returned error 401. |
| 03 | [PIM Quick Start](03_PIM_Quick_Start.png) | Privileged Identity Management interface and available feature descriptions. |
| 04 | [PIM dashboard data unavailable](04_PIM_Dashboard_Data_Unavailable.png) | PIM operational dashboard did not load; no activation test was completed. |
| 05 | [User inventory baseline](05_User_Inventory_Baseline.png) | Five directory identities, including the redacted lab administrator. |
| 06 | [User attributes and account status](06_User_Attributes_and_Account_Status.png) | Fictional employee IDs, job titles, departments and account enabled status. |
| 07 | [Security group inventory](07_Security_Group_Inventory.png) | Three assigned departmental security groups. |
| 08 | [Finance group membership](08_Finance_Group_Membership.png) | Daniel Carter is the only direct member. |
| 09 | [HR group membership](09_HR_Group_Membership.png) | Emma Wilson and Sarah Mitchell are direct members. |
| 10 | [IT group membership](10_IT_Group_Membership.png) | No direct members. |
| 11 | [Finance Portal access baseline](11_Finance_Portal_Access_Baseline.png) | Daniel Carter is the only listed user assignment to the simulated application. |
| 12 | [Global Administrator baseline](12_Global_Administrator_Baseline.png) | One directory-scoped user assignment; lab administrator identity redacted. |
| 13 | [Password Administrator baseline](13_Password_Administrator_Baseline.png) | No role assignments observed. |
| 14A | [Global Administrator role description](14A_Global_Administrator_Role_Description.png) | Role scope and representative administrative permissions. |
| 14B | [Global Administrator permissions](14B_Global_Administrator_Permissions.png) | Additional representative permissions; not an exhaustive permission inventory. |
| 15 | [Password Administrator role description](15_Password_Administrator_Role_Description.png) | Privileged password-management role description and representative permissions. |
| 16 | [Terminated user role validation](16_Terminated_User_Role_Validation.png) | Alex Morgan's user-specific directory role view shows no roles assigned. |
| 17 | [Offboarding remediation audit logs](17_Offboarding_Remediation_Audit_Logs.png) | Historical successful account disablement, refresh-token validity update, role removal and group removal events. |
| 18 | [Mover remediation audit logs](18_Mover_Remediation_Audit_Logs.png) | Historical successful user update, Finance Portal assignment removal and group membership changes. |

## Scope and interpretation

The screenshots substantiate the selected live configuration and historical audit events. The access recertification decisions, segregation of duties scenarios and proposed PIM controls are training exercises recorded in the [assessment workbook](../Project_02_Access_Recertification_Workbook.xlsx); they are not findings of current unauthorized access or native owner approvals.

The audit list does not show expanded event details for every group/role name. Current configuration corroborates the historical mover and leaver events, but actual application sign-in and full session termination were not independently tested.

For the overall methodology, results, risk assessment and recommended action plan, see the [assessment report](../Project_02_Identity_Governance_Assessment_Report.pdf).
