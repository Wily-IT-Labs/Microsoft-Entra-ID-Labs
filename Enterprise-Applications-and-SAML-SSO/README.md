# Enterprise Applications and SAML Single Sign-On (SSO)

## Objective
Practice enterprise application administration, group-based assignment, SAML configuration, claims and signing certificates in Microsoft Entra ID.

## Environment
- Microsoft Entra ID / Microsoft 365 Business Premium lab tenant
- Microsoft Entra SAML Toolkit and custom enterprise application `WilyTech-SAML-SSO-Test`
- Security group `SG-HR-Users`; test users Ana Garcia and Laura Rodriguez
- Microsoft My Apps

## Implementation
1. Added Microsoft Entra SAML Toolkit from the application gallery and assigned the HR security group.
2. Reviewed application properties, enabled sign-in, required assignment and enabled visibility.
3. Configured basic SAML settings and reviewed default identity claims. Verified the active signing certificate and SHA-256 signing algorithm; downloaded the Base64 public certificate.
4. Attempted to access the toolkit, which returned HTTP 403 with a message that the web app was stopped.
5. Created a custom enterprise application and assigned the same HR group. Enabled required assignment and visibility.
6. Worked through the SAML configuration editor using placeholder endpoints, reviewed attributes and claims, and configured group claims. Verified the active signing certificate.
7. Tested application discovery in My Apps using two different accounts.

## Validation results
| Test | Observed result |
|---|---|
| Ana (HR group) searches for custom app | Application visible |
| Laura searches for custom app | No results |
| Launch custom app | ERR_NAME_NOT_RESOLVED for placeholder domain |
| Launch Microsoft toolkit | HTTP 403: web app stopped |
| End-to-end SAML authentication | Not validated |

## Troubleshooting and limitations
The toolkit reported that its web app was stopped. The custom application uses a fictional `.example` domain, so DNS resolution is expected to fail. Neither error proves successful SAML authentication or a SAML authorization denial. My Apps tests establish visibility differences, not end-to-end access enforcement. A functioning service provider with matching entity ID, ACS URL, trusted signing certificate and claim mappings is required for full validation. The group claims editor screenshot shows the initial options, not the final saved selection.

## Skills demonstrated
Enterprise application administration, group assignment, SAML configuration workflow, claims mapping, certificate review, positive/negative application discovery tests and troubleshooting.

## Evidence
Screenshots are ordered chronologically. Tenant-specific identifiers, account email addresses and certificate thumbprints are masked where visible. Test display names and lab application names are retained for clarity. No certificate files, private keys or credentials are included.

### 01. App Gallery

![app-gallery](screenshots/01-app-gallery.png)

### 02. Toolkit Selection

![toolkit-selection](screenshots/02-toolkit-selection.png)

### 03. Toolkit Created

![toolkit-created](screenshots/03-toolkit-created.png)

### 04. Toolkit Group Assignment

![toolkit-group-assignment](screenshots/04-toolkit-group-assignment.png)

### 05. Toolkit Properties

![toolkit-properties](screenshots/05-toolkit-properties.png)

### 06. Toolkit Assignment Required

![toolkit-assignment-required](screenshots/06-toolkit-assignment-required.png)

### 07. Toolkit Saml Overview

![toolkit-saml-overview](screenshots/07-toolkit-saml-overview.png)

### 08. Toolkit Basic Configuration

![toolkit-basic-configuration](screenshots/08-toolkit-basic-configuration.png)

### 09. Toolkit Configuration Saved

![toolkit-configuration-saved](screenshots/09-toolkit-configuration-saved.png)

### 10. Toolkit Claims

![toolkit-claims](screenshots/10-toolkit-claims.png)

### 11. Toolkit Certificate

![toolkit-certificate](screenshots/11-toolkit-certificate.png)

### 12. Toolkit Test Settings

![toolkit-test-settings](screenshots/12-toolkit-test-settings.png)

### 13. Toolkit Http 403

![toolkit-http-403](screenshots/13-toolkit-http-403.png)

### 14. Custom App Created

![custom-app-created](screenshots/14-custom-app-created.png)

### 15. Custom Group Assignment

![custom-group-assignment](screenshots/15-custom-group-assignment.png)

### 16. Custom App Properties

![custom-app-properties](screenshots/16-custom-app-properties.png)

### 17. Custom Assignment Required

![custom-assignment-required](screenshots/17-custom-assignment-required.png)

### 18. Custom Basic Configuration Editor

![custom-basic-configuration-editor](screenshots/18-custom-basic-configuration-editor.png)

### 19. Custom Claims

![custom-claims](screenshots/19-custom-claims.png)

### 20. Group Claims Editor

![group-claims-editor](screenshots/20-group-claims-editor.png)

### 21. Custom Certificate

![custom-certificate](screenshots/21-custom-certificate.png)

### 22. Ana App Visible

![ana-app-visible](screenshots/22-ana-app-visible.png)

### 23. Placeholder Dns Error

![placeholder-dns-error](screenshots/23-placeholder-dns-error.png)

### 24. Laura App Not Visible

![laura-app-not-visible](screenshots/24-laura-app-not-visible.png)

