## Title
Authenticated Stored XSS in Members Product Comment Box Allows Arbitrary JavaScript Execution

## OWASP - Vulnerability
OWASP Top 10 2025 - A05 Injection

## Description
A Stored Cross-Site Scripting (`XSS`) vulnerability exists in the product comment feature at `https://members.pwnedbox.site/`. User input submitted to the `Comment` box is rendered without context-aware output encoding. A mixed-case `<ImG>` tag with an `onerror` handler executes arbitrary JavaScript in the members origin for every viewer of the product page.

## Vulnerable Endpoint
`https://members.pwnedbox.site/`

## Payload Used
```
  cybrnoob'"<><ImG srC=X onerror=alert(1)>
  cybrnoob'"<><ImG srC=X onerror=\u0061lert(1)>
```
## POC / Steps to Reproduce
1. Log in to the lab at `https://members.pwnedbox.site/` using the test credentials and open up any product page.
2. Insert the payload in the `Comment` box and see that it is executed and reflected in the source code.
   <img width="1920" height="1080" alt="SCR-20261130-csnl" src="https://github.com/user-attachments/assets/dc18f06e-55b0-4736-a182-de1fab1e79f2" />
    <img width="960" height="540" alt="SCR-20261130-csog" src="https://github.com/user-attachments/assets/163222bc-667b-4240-ac51-0fa3b5c4363b" />
    <img width="960" height="540" alt="SCR-20261130-cstg" src="https://github.com/user-attachments/assets/60d55480-2b78-4905-9083-a0f9a530cdc1" />

3. Submit the comment and reload the product page. The payload persists and executes in the members origin for every viewer.

4. Deliver the product page URL to a victim via phishing, malicious link, or social engineering; upon opening the link, the payload executes in the victim's browser origin without any user interaction beyond clicking the link.

## Impact / Risk
1. An attacker can steal session cookies and impersonate any user who views the stored content.
2. Malicious script can display fake login forms, steal credentials, or perform administrative actions in the CMS origin.
3. The script can redirect users, alter page content, or perform actions on their behalf.

## Recommendation
1. Never trust any user input. Treat all parameters as untrusted.
2. Sanitize the input and remove HTML tags server-side instead of relying on a case-sensitive blocklist.
3. Apply context-aware HTML encoding on output so reflected input is rendered as text and never as executable markup.
4. For inline scripts, use JSON encoding plus HTML-safe escaping of <, >, &, ', and ".
5. Use a vetted encoding library, add a restrictive Content Security Policy, and set HttpOnly and SameSite on session cookies as defense in depth.
