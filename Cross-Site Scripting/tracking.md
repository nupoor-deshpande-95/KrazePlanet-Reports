## Title
Unauthenticated Reflected XSS via JavaScript Object Injection in Tracking Search Parameter Allows Arbitrary JavaScript Execution

## OWASP - Vulnerability
OWASP Top 10 2025 - A05 Injection

## Description
An unauthenticated Reflected Cross-Site Scripting (`XSS`) vulnerability exists in the tracking page at `https://tracking.pwnedbox.site/`. The search term is reflected into an inline JavaScript object as `internalSearchTerm: "<term>", numOfSearchResultsReturned: <number>` without JavaScript-context encoding. An attacker can break out of the quoted string and inject arbitrary JavaScript, such as `alert(1)`, which executes in a victim's browser.

## Vulnerable Endpoint
`https://tracking.pwnedbox.site/`

## Payload Used
```
  ", internalSearchTerm: alert(1), numOfSearchResultsReturned: "  
```
## POC / Steps to Reproduce
1. Interacting with the search box at `https://tracking.pwnedbox.site/` shows how the content is reflected in the source code.
  - Here it can be seen that it reflects as `internalSearchTerm" <term>, numOfSearchResultsReturned: <number>`
    <img width="960" height="540" alt="SCR-20261129-tvsd" src="https://github.com/user-attachments/assets/db4bd9e3-77ca-422d-994e-52ed39224209" />
    <img width="960" height="540" alt="SCR-20261129-tvut" src="https://github.com/user-attachments/assets/2aa205d0-35f1-4632-abee-eb7371c3e3f0" />

2. Craft the below payload to escape the js notation and execute the payload `", internalSearchTerm: alert(1), numOfSearchResultsReturned: "`.
    <img width="960" height="540" alt="SCR-20261129-ubyc" src="https://github.com/user-attachments/assets/b3dc4401-1539-4470-a95e-e94b41066255" />
    <img width="960" height="540" alt="SCR-20261129-ucbr" src="https://github.com/user-attachments/assets/3be6a0df-e413-4e9f-ae19-157f3dcfa25f" />

## Impact / Risk
1. An attacker can steal session cookies and impersonate the victim.
2. Malicious script can display fake login forms and steal credentials.
3. The script can redirect users, alter page content, or perform actions on their behalf.

## Recommendation
1. Never trust any user input. Treat all parameters as untrusted.
2. Sanitize the input and remove HTML tags server-side instead of relying on a case-sensitive blocklist.
3. Apply context-aware HTML encoding on output so reflected input is rendered as text and never as executable markup.
4. For inline scripts, use JSON encoding plus HTML-safe escaping of <, >, &, ', and ".
5. Use a vetted encoding library, add a restrictive Content Security Policy, and set HttpOnly and SameSite on session cookies as defense in depth.
