# Entra ID Passwordless FIDO2

## Objective
Configure and validate passwordless authentication for a test user, then remove the temporary credential.

## Tools
Microsoft Entra admin center, Microsoft Authenticator for iOS, Outlook on the web.

## Results
A device-bound passkey was registered and its last-used date was verified. FIDO2 became the system-preferred MFA method. The Temporary Access Pass was deleted successfully. Outlook access succeeded, but the specific sign-in event did not expose authentication details, so the passkey usage was verified separately.

## Skills
MFA, FIDO2, passwordless authentication, temporary credential lifecycle, sign-in troubleshooting.

## Procedure and evidence

### 1. Review existing authentication methods

![Review existing authentication methods](screenshots/01-review-existing-authentication-methods.png)

### 2. Configure temporary access pass

![Configure temporary access pass](screenshots/02-configure-temporary-access-pass.png)

### 3. Investigate missing registration methods

![Investigate missing registration methods](screenshots/03-investigate-missing-registration-methods.png)

### 4. Review authentication policy

![Review authentication policy](screenshots/04-review-authentication-policy.png)

### 5. Review Authenticator settings

![Review Authenticator settings](screenshots/05-review-authenticator-settings.png)

### 6. Passkey registration success

![Passkey registration success](screenshots/06-passkey-registration-success.png)

### 7. Verify registered methods

![Verify registered methods](screenshots/07-verify-registered-methods.png)

### 8. Review sign in options

![Review sign in options](screenshots/08-review-sign-in-options.png)

### 9. Inspect incomplete sign in details

![Inspect incomplete sign in details](screenshots/09-inspect-incomplete-sign-in-details.png)

### 10. Verify passkey last used

![Verify passkey last used](screenshots/10-verify-passkey-last-used.png)

### 11. Confirm TAP deletion and FIDO2 preference

![Confirm TAP deletion and FIDO2 preference](screenshots/11-confirm-tap-deletion-and-fido2-preference.png)
