## Title
Unauthenticated Reflected XSS in `returnTo` Redirect Parameter Allows Arbitrary JavaScript Execution

## OWASP - Vulnerability
OWASP Top 10 2025 - A05 Injection

## Description
An unauthenticated Reflected Cross-Site Scripting (`XSS`) vulnerability exists in the redirect functionality at `https://go.pwnedbox.site/`. The `returnTo` parameter reflects user input into the HTTP response without context-aware output encoding, allowing an attacker to inject a `<script>` tag or an `<img>` tag with an `onerror` handler and execute arbitrary JavaScript in a victim's browser.

## Vulnerable Endpoint
`https://go.pwnedbox.site/`

## Payload Used
```
cybrnoob'"<><script>alert(1)</script>
cybrnoob'"<><img/src=x onerror=alert(1)>
```
## POC / Steps to Reproduce
1. Interact with the textboxes at `https://go.pwnedbox.site/` by inputing the preliminary escape sequence to see if the payload is reflected in the source code.
    <img width="756" height="491" alt="SCR-20261123-tzel" src="https://github.com/user-attachments/assets/17c7c7bf-c971-4bc2-a2b6-2071ae00990a" />
    <img width="756" height="491" alt="SCR-20261123-tzgw" src="https://github.com/user-attachments/assets/bcc874df-9250-4801-ab85-86d039867493" />

2. Redirect parameter 'returnTo' was found to be reflecting as can be confirmed from the screenshots below.
    <img width="1512" height="982" alt="SCR-20261123-twjp" src="https://github.com/user-attachments/assets/a2fbdfa6-a508-4d4d-8324-0eba9e13d87d" />
     <img width="756" height="491" alt="SCR-20261123-twng" src="https://github.com/user-attachments/assets/bd64217b-60e8-43c1-a849-4c570d5ee0b6" />

## Impact / Risk
1. An attacker can steal session cookies and impersonate the victim.
2. Malicious script can display fake login forms and steal credentials.
3. The script can redirect users, alter page content, or perform actions on their behalf.

## Recommendation
1. Never trust any user input. Treat the returnTo parameter as untrusted.
2. Sanitize the input and remove HTML tags server-side instead of relying on a case-sensitive blocklist.
3. Apply context-aware HTML encoding on output so reflected input is rendered as text and never as executable markup.
4. Use a vetted encoding library, add a restrictive Content Security Policy, and set HttpOnly and SameSite on session cookies as defense in depth.
