## Title
Unauthenticated Reflected XSS in Media Page Username Parameter Allows Arbitrary JavaScript Execution

## OWASP - Vulnerability
OWASP Top 10 2025 - A05 Injection

## Description
An unauthenticated Reflected Cross-Site Scripting (`XSS`) vulnerability exists in the media page at `https://media.pwnedbox.site/`. The username value is reflected in two places — the top of the webpage and the URL's `username` parameter — without context-aware output encoding. An attacker can inject an `<img>` tag with a broken src and `onerror` handler, causing arbitrary JavaScript to execute in a victim's browser.

## Vulnerable Endpoint
`https://media.pwnedbox.site/`

## Payload Used
```
cybrnoob'"<><img scr=x onerror=alert(1)>
```
## POC / Steps to Reproduce
1. Interact with the page at `https://media.pwnedbox.site/` and observe that the username reflects on the screen in 2 places.
  - Top of the webpage
  - URL with the username parameter
2. Inject appropriate parameter to see if is executed and reflected in source code.
    <img width="960" height="540" alt="SCR-20261129-dcdn" src="https://github.com/user-attachments/assets/da983746-7c77-4a1d-8eab-07955524619b" />
    <img width="960" height="540" alt="SCR-20261129-dcfa" src="https://github.com/user-attachments/assets/fb8545f5-c51f-475d-a451-07ffea72eed2" />
     
## Impact / Risk
1. An attacker can steal session cookies and impersonate the victim.
2. Malicious script can display fake login forms and steal credentials.
3. The script can redirect users, alter page content, or perform actions on their behalf.

## Recommendation
1. Never trust any user input. Treat fname and lname as untrusted.
2. Sanitize the input and remove HTML tags server-side instead of relying on a case-sensitive blocklist.
3. Apply context-aware HTML encoding on output so reflected input is rendered as text and never as executable markup.
4. Use a vetted encoding library, add a restrictive Content Security Policy, and set HttpOnly and SameSite on session cookies as defense in depth.
