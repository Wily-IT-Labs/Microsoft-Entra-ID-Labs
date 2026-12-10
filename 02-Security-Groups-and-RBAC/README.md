# Lab 02 — Microsoft Entra ID Security Groups & RBAC

## Objective
Implement group-based administrative access using the Password Administrator role and validate least privilege through a simulated help desk ticket.

## Environment
Microsoft Entra admin center, WilyTech lab tenant, Microsoft 365 Business Premium, browser private session. Test accounts: WilyTech IT Support and Ana Garcia.

## Scenario — Ticket #3002
A test employee forgot her password. The help desk technician must reset it without receiving Global Administrator privileges.

## Implementation
1. Created the `SG_IT_Helpdesk` security group with Entra role assignment enabled.
2. Added WilyTech IT Support as a member.
3. Assigned the built-in Password Administrator role to the group at directory scope.
4. Verified the user's assignment path was inherited through the group.
5. Signed in as the technician and successfully reset Ana Garcia's password.
6. Checked that internal user creation and deletion controls were disabled in the portal.
7. Observed an audit-log access denial (401) in the restricted session.
8. Reviewed the successful password reset audit event from the administrative session and verified the initiating technician and target user.

## Validation results
| Test | Observed result |
|---|---|
| Group-based role inheritance | Confirmed |
| Password reset | Success |
| Create internal user | Disabled in UI |
| Delete user | Disabled in user profile |
| Audit logs in restricted session | Access denied (401) |
| Audit event | Success; actor and target verified |

External user invitation remained visible; it was not tested. No API-level authorization tests were performed. The temporary password was exposed in the original screenshot; rotate it before further use. A subsequent employee sign-in was not verified.

## Skills demonstrated
Microsoft Entra ID, IAM, RBAC, role-assignable security groups, least privilege, delegated password administration, audit investigation, access validation and evidence handling.

## Evidence
Screenshots are ordered chronologically. Sensitive values are covered with opaque redactions; original screenshots are not included.

### 01 — Initial Groups

![initial-groups](screenshots/01-initial-groups.png)

### 02 — Group Configuration

![group-configuration](screenshots/02-group-configuration.png)

### 03 — Group Created

![group-created](screenshots/03-group-created.png)

### 04 — Group Membership

![group-membership](screenshots/04-group-membership.png)

### 05 — Role List

![role-list](screenshots/05-role-list.png)

### 06 — Password Administrator Selected

![password-administrator-selected](screenshots/06-password-administrator-selected.png)

### 07 — Group Role Assignment

![group-role-assignment](screenshots/07-group-role-assignment.png)

### 08 — Inherited Role

![inherited-role](screenshots/08-inherited-role.png)

### 09 — Technician Session

![technician-session](screenshots/09-technician-session.png)

### 10 — Reset Password Dialog

![reset-password-dialog](screenshots/10-reset-password-dialog.png)

### 11 — Password Reset Success

![password-reset-success](screenshots/11-password-reset-success.png)

### 12 — Create User Restricted

![create-user-restricted](screenshots/12-create-user-restricted.png)

### 13 — Audit Log List

![audit-log-list](screenshots/13-audit-log-list.png)

### 14 — Audit Access Denied

![audit-access-denied](screenshots/14-audit-access-denied.png)

### 15 — Audit Event Success

![audit-event-success](screenshots/15-audit-event-success.png)

### 16 — Audit Actor

![audit-actor](screenshots/16-audit-actor.png)

### 17 — Audit Target

![audit-target](screenshots/17-audit-target.png)
