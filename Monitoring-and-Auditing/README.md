# Microsoft Entra ID — Monitoring and Auditing

## Objective
Investigate successful and failed sign-ins, review authentication and device context, and trace administrative application changes using Microsoft Entra ID logs.

## Environment
- Microsoft Entra admin center
- WilyTech lab tenant
- Test users: Ana Garcia and David Torres
- Enterprise application: WilyTech-SAML-SSO-Test

## Procedure and findings

### 1. Sign-in investigation
Navigate to **Entra ID > Monitoring & health > Sign-in logs** and open an interactive sign-in event.

Ana's sign-in to the SAML test application was recorded as successful by Entra ID. This does not establish successful access to the destination application, which used a placeholder URL in the previous lab.

- Basic info: Success; single-factor authentication requirement; additional details reference MFA satisfied by a token claim.
- Location: United States, matched named location `LOC_United_States`. IP geolocation is approximate.
- Device: Edge; Windows10 as reported by the log; Managed: No; Compliant: No; no device ID or join type displayed.
- Authentication details: previously satisfied authentication, succeeded.
- Conditional access: Security Defaults, Success. This is not evidence of a custom Conditional Access policy being enforced.

### 2. Failed sign-in troubleshooting
A test sign-in using David Torres with an incorrect password produced an error. The sign-in log recorded Failure and error code **50126** (invalid username or password). In a support scenario, verify the username and credentials and follow the approved password reset process if needed. No password reset or successful retry was verified in this exercise.

### 3. Administrative audit investigation
Navigate to **Monitoring & health > Audit logs** and open the **Update application** event.

- Activity: Update application; category ApplicationManagement; status Success.
- Initiated by: User; object ID present, display name blank. The actor's name was not independently confirmed.
- Target: Application, WilyTech-SAML-SSO-Test.
- Modified Properties: GroupMembershipClaims changed from `[]` to `["ApplicationGroup"]`. This corresponds to configuring group claims for groups assigned to the application. The included updated properties entry also references GroupMembershipClaims.

## Evidence

### 01. Sign In Logs

![sign-in-logs](screenshots/01-sign-in-logs.png)

### 02. Successful Sign In

![successful-sign-in](screenshots/02-successful-sign-in.png)

### 03. Location And Ip

![location-and-ip](screenshots/03-location-and-ip.png)

### 04. Device Information

![device-information](screenshots/04-device-information.png)

### 05. Authentication Details

![authentication-details](screenshots/05-authentication-details.png)

### 06. Conditional Access

![conditional-access](screenshots/06-conditional-access.png)

### 07. Failed Password

![failed-password](screenshots/07-failed-password.png)

### 08. Failed Sign In 50126

![failed-sign-in-50126](screenshots/08-failed-sign-in-50126.png)

### 09. Audit Logs

![audit-logs](screenshots/09-audit-logs.png)

### 10. Audit Activity

![audit-activity](screenshots/10-audit-activity.png)

### 11. Audit Actor

![audit-actor](screenshots/11-audit-actor.png)

### 12. Audit Target

![audit-target](screenshots/12-audit-target.png)

### 13. Modified Properties

![modified-properties](screenshots/13-modified-properties.png)

## Skills demonstrated
- Sign-in log analysis and authentication troubleshooting
- Device and location context interpretation
- Security Defaults result review
- Audit event investigation and configuration change tracking
- Privacy-conscious evidence documentation

## Conclusion
The monitoring and auditing exercises were completed. Actor identity resolution and end-to-end SAML service-provider validation remain unverified. Identifiers, IP addresses and selected account details are masked in the published evidence.
