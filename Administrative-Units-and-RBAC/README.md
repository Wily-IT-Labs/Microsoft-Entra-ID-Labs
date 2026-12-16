# Microsoft Entra ID | Administrative Units and RBAC

I delegated password resets for Human Resources to Ana Garcia by assigning the built-in **Helpdesk Administrator** role at the **AU-HR** scope. I tested two lab accounts and checked the successful reset against the directory audit log.

## Test results

| Account | Scope | Expected behavior | Observed result |
| --- | --- | --- | --- |
| Sofia Ramirez | Inside AU-HR | Allow reset | Entra confirmed the password reset. |
| Carlos Martinez | Outside AU-HR | Deny reset | The portal blocked the action before confirmation. |

The two results matched the expected access boundaries. The denial message was generic, so it does not establish the precise reason for the block.

## Configuration

1. Opened [Administrative units](screenshots/01.png) and created AU-HR for the HR department.
2. Selected [Helpdesk Administrator](screenshots/02.png), assigned Ana Garcia and [reviewed the assignment](screenshots/03.png).
3. Checked the [creation and assignment notifications](screenshots/04.png). In Ana's assigned roles, I verified that **Resource name** was AU-HR and **Assignment path** was Direct.
4. [Added Sofia Ramirez](screenshots/06.png) directly to AU-HR. Carlos remained outside the unit.

![Ana Garcia's direct role assignment scoped to AU-HR](screenshots/05.png)

## Access tests

In a separate browser session as Ana, I opened [Sofia's profile in AU-HR](screenshots/07.png) and completed the reset.

![Successful password reset for Sofia](screenshots/08.png)

I then opened Carlos's profile from the directory. The portal displayed a permissions warning and blocked the reset.

![Reset blocked for Carlos](screenshots/09.png)

## Audit verification

On December 15, 2026 at 11:05:36 PM local time, the directory recorded **Reset password (by admin)** under **UserManagement** with status **Success**. I checked the actor and target on the same event to confirm who performed the reset and which account changed.

| Event field | Verified value | Evidence |
| --- | --- | --- |
| Initiated by | Ana Garcia | [Actor and status](screenshots/11.png) |
| Target | Sofia Ramirez | [Target details](screenshots/12.png) |

![Directory audit events for the reset](screenshots/10.png)

The evidence for Carlos is the portal message. The audit event above documents Sofia's successful reset only.

## Evidence handling

Screenshots retain lab display names for traceability. Temporary credentials, IP addresses, tenant domains and object IDs have been excluded.
