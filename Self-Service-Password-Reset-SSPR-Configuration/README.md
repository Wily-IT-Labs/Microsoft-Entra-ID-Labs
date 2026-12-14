# Lab 05 — Self-Service Password Reset (SSPR)

Part 1 of Lab 05 — SSPR, Enterprise Applications & SSO.

## Objective
Configure and validate self-service password recovery for a pilot HR security group in Microsoft Entra ID.

## Environment
Microsoft Entra ID, Microsoft 365 Business Premium, SG-HR-Users, cloud test user Ana Garcia, Microsoft Authenticator and SMS.

## Implementation
- Enabled SSPR for the selected HR group and saved the policy.
- Configured two verification methods, registration at sign-in, and a 180-day reconfirmation interval.
- Reviewed password reset notifications and enabled authentication methods.
- Registered a phone and used Microsoft Authenticator.

## Troubleshooting
The initial reset attempt reported that the account was not enabled for password reset. Verified direct group membership, active licensing and registration reporting. The report showed Registered but Not Enabled. Rechecked and saved the selected-group policy, then retried. Recovery became available; the exact cause was not independently established (policy propagation is a possible explanation).

## Validation
SMS verification was followed by Authenticator number matching. Microsoft displayed a successful password reset confirmation. Outlook was subsequently accessible and a password notification appeared in the inbox. The screenshot alone does not establish which sign-in method was used.

## Status
SSPR reset successful. Enterprise Applications and SSO are outside this package and remain pending. Sensitive phone and verification values are masked in selected evidence.

## Evidence

### 01 — Registration

![registration](screenshots/01-registration.png)

### 02 — Notifications

![notifications](screenshots/02-notifications.png)

### 03 — Authentication Policies

![authentication-policies](screenshots/03-authentication-policies.png)

### 04 — Security Info

![security-info](screenshots/04-security-info.png)

### 05 — Reset Request

![reset-request](screenshots/05-reset-request.png)

### 06 — Initial Error

![initial-error](screenshots/06-initial-error.png)

### 07 — Group Membership

![group-membership](screenshots/07-group-membership.png)

### 08 — License Validation

![license-validation](screenshots/08-license-validation.png)

### 09 — Registration Report

![registration-report](screenshots/09-registration-report.png)

### 10 — Sspr Not Enabled

![sspr-not-enabled](screenshots/10-sspr-not-enabled.png)

### 11 — Policy Saved

![policy-saved](screenshots/11-policy-saved.png)

### 12 — Sms Verification

![sms-verification](screenshots/12-sms-verification.png)

### 13 — Second Method

![second-method](screenshots/13-second-method.png)

### 14 — Number Matching

![number-matching](screenshots/14-number-matching.png)

### 15 — New Password

![new-password](screenshots/15-new-password.png)

### 16 — Reset Success

![reset-success](screenshots/16-reset-success.png)

### 17 — Outlook Validation

![outlook-validation](screenshots/17-outlook-validation.png)
