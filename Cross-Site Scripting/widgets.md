## Title
Reflected XSS in Reddit Comments Widget via Unquoted id Attribute Injection Allows Arbitrary JavaScript Execution

## OWASP - Vulnerability
OWASP Top 10 2025 - A05 Injection

## Description
An unauthenticated Reflected Cross-Site Scripting (`XSS`) vulnerability exists in the Reddit comments widget at `https://widgets.pwnedbox.site/`. The post_id path segment is reflected into an unquoted HTML id attribute without appropriate encoding, so a crafted value breaks out of the attribute and injects an image element whose onerror handler executes arbitrary JavaScript in the `widgets.pwnedbox.site` origin.


## Vulnerable Endpoint
`https://widgets.pwnedbox.site/`

## Payload Used
```
  t3_u9po1ls@t><img src=x onerror=alert(1)>  
```
## POC / Steps to Reproduce
1. Interacting with the content at `https://widgets.pwnedbox.site/` shows how the content is reflected in the source code.
2. Craft the below payload to escape the js notation and execute the payload `t3_u9po1ls@t><img src=x onerror=alert(1)>  `.
    <img width="1920" height="1080" alt="SCR-20261129-uoif" src="https://github.com/user-attachments/assets/d8f9e313-f615-4c57-9d09-0da9762d4dc0" />
    <img width="960" height="540" alt="SCR-20261129-uoov" src="https://github.com/user-attachments/assets/166fa8e4-263a-4da5-95f0-cdec9bcaa96d" />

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
