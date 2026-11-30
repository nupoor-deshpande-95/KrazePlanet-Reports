## Title
Stored XSS in IssuePilot Bug Submission Form Leads to Admin Session Hijacking and Account Takeover

## OWASP - Vulnerability
OWASP Top 10 2025 - A05 Injection

## Description
A Stored Cross-Site Scripting (`XSS`) vulnerability exists in the Submit a bug form at `https://issuepilot.pwnedbox.site/`. User input submitted to the `Description, Steps to Reproduce, Expected Behaviour, and Actual Behaviour` fields is stored and rendered in the admin panel without context-aware output encoding. An unauthenticated attacker can submit an external script payload that fires when an administrator views the bug report, capturing the admin's PHPSESSID and allowing full admin account takeover.

## Vulnerable Endpoint
`https://issuepilot.pwnedbox.site/`

## Payload Used
```
  '"><script src=https://xss.report/c/cybrnoob></script>
```
## POC / Steps to Reproduce
1. Interact with the interface at `https://issuepilot.pwnedbox.site/` and submit the payloads at the `Submit a bug` form as seen below.
    <img width="960" height="540" alt="SCR-20261130-qckw" src="https://github.com/user-attachments/assets/c0f03bd9-da53-48fd-b759-d571b0c22211" />

2. Login to the admin panel to view the submitted enquiry and see if the payload is reflected in the source code.
  - Here it can be seen that it reflects in four input boxes - `Description`, `Steps to Reproduce`, `Expected Behaviour` and `Actual Behaviour`.
    <img width="960" height="540" alt="SCR-20261130-qcru" src="https://github.com/user-attachments/assets/548f4540-75bd-438b-934a-3421d8b4bfd9" />
    <img width="960" height="540" alt="SCR-20261130-qcte" src="https://github.com/user-attachments/assets/65a4810e-8915-4016-b34a-12aecf4cedb2" />
    <img width="960" height="540" alt="SCR-20261130-qcxx" src="https://github.com/user-attachments/assets/e1f02fe9-31fe-4905-88de-e440c2003292" />

3. The payload includes a callback to the attacker controlled domain wherein the captured session content will be displayed.
    <img width="960" height="540" alt="SCR-20261130-qdki" src="https://github.com/user-attachments/assets/e9aa5b4a-0a33-4353-9c58-579921e8ea52" />
    
4. Using the `PHPSESSID` captured at the attacker controlled domain, try to login to the admin panel.
  - Here we open an incognito window and successfully login to the admin account using the captured cookie.
    <img width="960" height="540" alt="SCR-20261130-qeko" src="https://github.com/user-attachments/assets/9943172f-2418-4e9e-8870-5e6f79c25e8d" />
    <img width="960" height="540" alt="SCR-20261130-qepf" src="https://github.com/user-attachments/assets/06db02ab-3ef1-476d-bf23-f07a4a414e68" />

5. With the captured admin session, the attacker has full administrative access to the application, including viewing, modifying, or exfiltrating all stored content and any other data available to the admin role.

## Impact / Risk
1. An attacker can steal session cookies and impersonate any user who views the stored content.
2. Malicious script can display fake login forms, steal credentials, or perform administrative actions in the CMS origin.
3. The script can redirect users, alter page content, or perform actions on their behalf.

## Recommendation
1. Never trust any user input. Treat all parameters as untrusted.
2. Sanitize the input and remove HTML tags server-side instead of relying on a case-sensitive blocklist.
3. Apply context-aware HTML encoding on output so reflected input is rendered as text and never as executable markup.
4. For inline scripts, use JSON encoding plus HTML-safe escaping of <, >, &, ', and ".
5. Set the PHPSESSID cookie with HttpOnly, Secure, and SameSite=Strict/Lax so it cannot be read via JavaScript.
6. Use a vetted encoding library, add a restrictive Content Security Policy, and set HttpOnly and SameSite on session cookies as defense in depth.
