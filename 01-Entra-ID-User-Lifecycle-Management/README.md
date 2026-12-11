# Microsoft Entra ID | User Lifecycle Management

## Overview
This hands-on lab simulates employee onboarding, account maintenance, offboarding, recovery, bulk provisioning, and external collaboration in a Microsoft Entra ID cloud tenant (WilyTech).

## Environment
- Microsoft Entra admin center
- Microsoft 365 admin center and Business Premium trial
- Microsoft Authenticator, Outlook on the web, SharePoint Online, OneDrive
- CSV bulk user creation

## Implementation and validation
| Task | Result |
|---|---|
| Create cloud user Laura Rodriguez | Completed |
| Assign group membership and edit HR job attributes | Completed; membership count visible, exact group names not captured |
| Reset password and require password change | Completed |
| Authenticator registration and sign-in | Registration prompted; successful sign-in reported |
| Disable account and test access | Blocked sign-in observed |
| Re-enable account | Successful sign-in reported |
| Delete and restore user | Restoration confirmed |
| Bulk create users via CSV | Submission successful; directory increased from five users after restoration to ten |
| Invite B2B guest | Invitation submitted successfully |
| Guest redemption | Pending; invitation email not received |
| Assign Business Premium license | Saved successfully; available seats decreased from 22 to 21 |
| Validate Outlook, SharePoint and OneDrive | All three interfaces opened as Laura |

## Procedure
1. Create a member account and populate job information (HR Coordinator, HR department). Review group memberships.
2. Reset the password, sign in as the test user, change the temporary password and follow the Authenticator registration prompt.
3. Disable the account, attempt a fresh sign-in, then re-enable it and retest.
4. Delete the test user, locate it in Deleted users, and restore it within the 30-day recovery window.
5. Download the bulk creation template, populate the CSV, upload and submit it. Refresh the user directory to verify the new accounts.
6. Invite an external consultant as a Guest without administrative roles. The invitation was resent, but redemption was not verified.
7. In Microsoft 365 admin center, set usage location to United States and assign Business Premium. Confirm the saved change.
8. Sign in as Laura and open Outlook, SharePoint and OneDrive. These checks verify access to the interfaces, not every resource permission or mail delivery.

## Security considerations
Use least privilege, unique temporary passwords, MFA, and authorized test accounts. Redact credentials, personal email addresses and directory identifiers before publishing. The original CSV containing passwords is intentionally excluded. Guest acceptance remains pending; no guest resource access is claimed.

## Evidence

### 01 Initial User List

![01-initial-user-list](screenshots/01-initial-user-list.png)

### 02 User Overview

![02-user-overview](screenshots/02-user-overview.png)

### 03 Job Attributes

![03-job-attributes](screenshots/03-job-attributes.png)

### 04 Password Reset

![04-password-reset](screenshots/04-password-reset.png)

### 05 Password Change Required

![05-password-change-required](screenshots/05-password-change-required.png)

### 06 Authenticator Registration

![06-authenticator-registration](screenshots/06-authenticator-registration.png)

### 07 Account Disabled

![07-account-disabled](screenshots/07-account-disabled.png)

### 08 Blocked Sign In

![08-blocked-sign-in](screenshots/08-blocked-sign-in.png)

### 09 Account Enabled

![09-account-enabled](screenshots/09-account-enabled.png)

### 10 Delete User Confirmation

![10-delete-user-confirmation](screenshots/10-delete-user-confirmation.png)

### 11 User List After Deletion

![11-user-list-after-deletion](screenshots/11-user-list-after-deletion.png)

### 12 Deleted Users

![12-deleted-users](screenshots/12-deleted-users.png)

### 13 Restore Success

![13-restore-success](screenshots/13-restore-success.png)

### 14 Bulk Operation Menu

![14-bulk-operation-menu](screenshots/14-bulk-operation-menu.png)

### 15 Bulk Create Submitted

![15-bulk-create-submitted](screenshots/15-bulk-create-submitted.png)

### 16 Bulk Operation Limitations

![16-bulk-operation-limitations](screenshots/16-bulk-operation-limitations.png)

### 17 Bulk Created User List

![17-bulk-created-user-list](screenshots/17-bulk-created-user-list.png)

### 18 Guest Invitation Basics

![18-guest-invitation-basics](screenshots/18-guest-invitation-basics.png)

### 19 Guest Properties

![19-guest-properties](screenshots/19-guest-properties.png)

### 20 Guest Assignments

![20-guest-assignments](screenshots/20-guest-assignments.png)

### 21 Guest Invitation Success

![21-guest-invitation-success](screenshots/21-guest-invitation-success.png)

### 22 Guest Invitation Pending

![22-guest-invitation-pending](screenshots/22-guest-invitation-pending.png)

### 23 License Before

![23-license-before](screenshots/23-license-before.png)

### 24 License Assigned

![24-license-assigned](screenshots/24-license-assigned.png)

### 25 Outlook Access

![25-outlook-access](screenshots/25-outlook-access.png)

### 26 Sharepoint Access

![26-sharepoint-access](screenshots/26-sharepoint-access.png)

### 27 Onedrive Access

![27-onedrive-access](screenshots/27-onedrive-access.png)
