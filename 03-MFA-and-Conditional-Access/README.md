# Microsoft Entra ID — MFA and Conditional Access

## Objective
Configure and validate a group-scoped multifactor authentication (MFA) policy using Microsoft Entra ID Conditional Access in a test tenant.

## Environment
- Microsoft Entra admin center
- Microsoft 365 Business Premium lab subscription
- Test users and security groups

## Implementation
1. Reviewed authentication method policies and verified Microsoft Authenticator was enabled for all users.
2. Reviewed OTP, number matching, application name and geographic context settings. Context settings were Microsoft-managed.
3. Created the security group `SG_MFA_Required` and verified Ana Garcia was a direct member.
4. Created `CA_Require_MFA` in Report-only mode. Corrected the initial missing identity and resource assignments, targeting the test group and all resources.
5. Configured Grant access with Require multifactor authentication. No additional session controls were needed. Reviewed conditions and client app settings.
6. Reviewed available sign-in methods and sign-in logs. The initial sign-in did not demonstrate policy enforcement; the Report-only tab showed Not applicable for that event.
7. Used What If to simulate a Windows browser sign-in. The policy appeared under Policies that will apply with Require multifactor authentication.
8. Repeated the simulation with a user outside the policy scope. The policy appeared under Policies that will not apply, with Users and groups as the reason.

## Validation results
| Test | Result |
|---|---|
| Group-scoped policy configuration | Verified |
| In-scope What If simulation | Policy applies |
| Out-of-scope What If simulation | Policy does not apply — Users and groups |
| Live MFA enforcement by this policy | Not tested |

## Security considerations
The policy remains in Report-only mode; Security Defaults were not intentionally disabled for this exercise. What If validates simulated applicability, not actual enforcement. The sign-in QR code screenshot is excluded. Tenant identifiers, group object IDs and user email are redacted where visible in selected evidence. Test display names are retained.

## Skills demonstrated
Identity and access management, security group administration, authentication methods, Conditional Access, MFA policy configuration, sign-in log analysis, troubleshooting and policy scope validation.

## Evidence

### 1. Authentication Methods

![authentication-methods](screenshots/01-authentication-methods.png)

### 2. Authenticator Target

![authenticator-target](screenshots/02-authenticator-target.png)

### 3. Authenticator Number Matching

![authenticator-number-matching](screenshots/03-authenticator-number-matching.png)

### 4. Application Name Context

![application-name-context](screenshots/04-application-name-context.png)

### 5. Location Context

![location-context](screenshots/05-location-context.png)

### 6. Security Group Created

![security-group-created](screenshots/06-security-group-created.png)

### 7. Group Membership

![group-membership](screenshots/07-group-membership.png)

### 8. Policy Created

![policy-created](screenshots/08-policy-created.png)

### 9. Policy Details

![policy-details](screenshots/09-policy-details.png)

### 10. Require Mfa

![require-mfa](screenshots/10-require-mfa.png)

### 11. Conditions

![conditions](screenshots/11-conditions.png)

### 12. Client Apps

![client-apps](screenshots/12-client-apps.png)

### 13. Sign In Options

![sign-in-options](screenshots/13-sign-in-options.png)

### 14. Sign In Log Not Applicable

![sign-in-log-not-applicable](screenshots/14-sign-in-log-not-applicable.png)

### 15. What If Conditions

![what-if-conditions](screenshots/15-what-if-conditions.png)

### 16. What If Policy Applies

![what-if-policy-applies](screenshots/16-what-if-policy-applies.png)

### 17. What If Policy Not Applicable

![what-if-policy-not-applicable](screenshots/17-what-if-policy-not-applicable.png)
