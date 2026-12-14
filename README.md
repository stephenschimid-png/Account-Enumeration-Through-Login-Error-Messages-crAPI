# Vulnerability Report: Account Enumeration Through Login Error Messages

## 1. Finding Overview

| Field | Details |
|---|---|
| Vulnerability | User Account Enumeration |
| Affected endpoint | `POST /identity/api/auth/login` |
| Component | Authentication |
| Category | Information Disclosure |
| Preliminary severity | Low |
| Status | Confirmed |
| Environment | Local OWASP crAPI lab |

## 2. Description

The login endpoint reveals whether an email address is registered by returning different error messages depending on the existence of the supplied account.

During testing, an existing account submitted with an incorrect password returned:

`Invalid Credentials`

A nonexistent email address returned:

`Given Email is not registered!`

Although both requests returned HTTP 401 Unauthorized, the different response messages allowed the tester to distinguish registered accounts from unregistered email addresses.

The response body lengths also differed:

- Existing account: 76 bytes.
- Nonexistent account: 88 bytes.

Repeated testing produced consistent results.

## 3. Steps to Reproduce

1. Open Burp Suite and navigate to Proxy → HTTP history.
2. Locate the login request:
   `POST /identity/api/auth/login`
3. Send the request to Burp Repeater.
4. Submit an existing test account's email address with an incorrect password.
5. Record the HTTP status, response message and response length.
6. Change only the email address to a fictitious address.
7. Keep the incorrect password unchanged.
8. Submit the request and compare the responses.
9. Repeat the comparison to verify consistency.

## 4. Evidence

| Observation | Existing account | Nonexistent account |
|---|---|---|
| HTTP status | 401 | 401 |
| Response message | Invalid Credentials | Given Email is not registered! |
| Authentication token | Not returned | Not returned |
| Response body length | 76 bytes | 88 bytes |


### Evidence 1: Existing account with incorrect password

![Existing account login response](evidence/Screenshot_2026-12-14_04-58-55.png)

### Evidence 2: Nonexistent email address

![Nonexistent account login response](evidence/Screenshot_2026-12-14_04-59-56.png)



The responses consistently revealed whether the submitted email address belonged to an existing account.

## 5. Security Impact

An attacker could use this behavior to identify registered users without knowing their passwords.

This information could support further attacks, including:

- Targeted phishing campaigns.
- Password spraying.
- Credential stuffing.
- Targeted password-reset abuse.

Account enumeration does not directly provide account access, but it reduces uncertainty for attackers conducting subsequent attacks.

## 6. Root Cause

The authentication endpoint appears to use different error responses for nonexistent accounts and incorrect passwords.

This exposes account-existence information through the application's authentication response.

## 7. Recommended Remediation

1. Return a generic authentication error for both nonexistent accounts and incorrect passwords.
2. Use consistent response structures and avoid unnecessary differences in response lengths.
3. Review authentication processing for observable timing differences.
4. Implement appropriate rate limiting and authentication monitoring.
5. Log suspicious repeated authentication attempts without exposing account information to clients.

Example generic response:

```json
{
  "message": "Invalid email or password"
}
```

## 8. Conclusion

The assessment confirmed account enumeration through distinguishable login error messages.

The vulnerability was reproducible using two controlled test cases and repeated requests.

The application should standardize authentication failure responses to prevent disclosure of registered account information.

## 9. Testing Limitations

- Testing was performed in a controlled local laboratory environment.
- No real user accounts were targeted.
- No account takeover was attempted.
- The finding demonstrates account enumeration, not successful password compromise.
- The severity assessment is preliminary and may change depending on the deployment context.
