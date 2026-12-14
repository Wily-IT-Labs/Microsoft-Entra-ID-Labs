# Microsoft Entra ID — Location-Based Conditional Access

## Objective
Configure and validate a geographic access restriction for a pilot group, excluding United States sign-ins from a block policy while evaluating sign-ins outside the United States.

## Environment
- Microsoft Entra ID / Microsoft 365 Business Premium lab
- Conditional Access, Named Locations, What If, and Sign-in logs
- Non-administrative test account and Outlook Web

## Configuration
1. Create a country-based named location `LOC_United_States` using IP-based geolocation (IPv4 and IPv6). Leave unknown countries excluded from this named location.
2. Create `CA_Block_Outside_US` and assign the pilot security group.
3. Target all resources. Configure the location condition to include any location and exclude `LOC_United_States`.
4. Set Grant to **Block access** and retain **Report-only** mode.
5. Evaluate the policy using What If with Windows, Browser, and matching public IP and country values.

## Validation results
| Test | Observed result |
| --- | --- |
| United States simulation | Block policy did not apply; reason: Location |
| Dominican Republic simulation | Block policy matched; grant control: Block access |
| Real Outlook Web sign-in from Dominican Republic | Sign-in succeeded; location recorded as Santo Domingo |
| Real sign-in MFA evaluation | `CA_Require_MFA`: Report-only: Success |
| Real sign-in geographic evaluation | `CA_Block_Outside_US`: Report-only: Failure |

The MFA requirement was satisfied for the evaluated sign-in. The geographic policy would deny matching access if enforced. No actual block was performed because the policies remained in Report-only mode.

## Troubleshooting
The What If interface required both IP address and country when either was supplied. A service connection error occurred during the international simulation; a subsequent attempt returned the expected policy match.

## Evidence

### Named Location Configuration

![01-named-location-configuration](screenshots/01-named-location-configuration.png)

### Named Location Created

![02-named-location-created](screenshots/02-named-location-created.png)

### Policy Created

![03-policy-created](screenshots/03-policy-created.png)

### Policy Details

![04-policy-details](screenshots/04-policy-details.png)

### Policy Conditions

![05-policy-conditions](screenshots/05-policy-conditions.png)

### What If Location Input

![06-what-if-location-input](screenshots/06-what-if-location-input.png)

### Us Applicable Policies

![07-us-applicable-policies](screenshots/07-us-applicable-policies.png)

### Us Block Policy Not Applicable

![08-us-block-policy-not-applicable](screenshots/08-us-block-policy-not-applicable.png)

### What If Service Error

![09-what-if-service-error](screenshots/09-what-if-service-error.png)

### Dominican Republic Simulation

![10-dominican-republic-simulation](screenshots/10-dominican-republic-simulation.png)

### Real Sign In Events

![11-real-sign-in-events](screenshots/11-real-sign-in-events.png)

### Real Sign In Location

![12-real-sign-in-location](screenshots/12-real-sign-in-location.png)

### Real Sign In Policy Evaluation

![13-real-sign-in-policy-evaluation](screenshots/13-real-sign-in-policy-evaluation.png)

## Security considerations
Public IP addresses, account identifiers and request IDs are redacted where visible in the selected evidence. Country-level geolocation is approximate and can be affected by VPNs or proxies. Before enforcement, review pilot results, exclude emergency access accounts, and plan replacement protections if security defaults must be disabled. Reset the shared test account password and revoke its sessions after testing (cleanup recommended, not verified).

## Skills demonstrated
Conditional Access policy design, named locations, geographic access controls, policy simulation, sign-in log analysis, MFA evaluation, and troubleshooting.
