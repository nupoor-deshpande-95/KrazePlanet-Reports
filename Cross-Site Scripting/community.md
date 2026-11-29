## Title
Authenticated Stored XSS in Community Discussion Section Allows Arbitrary JavaScript Execution

## OWASP - Vulnerability
OWASP Top 10 2025 - A05 Injection

## Description
A Stored Cross-Site Scripting (`XSS`) vulnerability exists in the community discussion section at `https://community.pwnedbox.site/`. User input posted to `Join the discussion` is rendered without context-aware output encoding. A mixed-case `<ImG>` tag with an `onerror` handler executes arbitrary JavaScript in the community origin for every viewer of the discussion.

## Vulnerable Endpoint
`https://community.pwnedbox.site/`

## Payload Used
```
  cybrnoob'"<><ImG srC=X onerror=alert(1)>
  cybrnoob'"<><ImG srC=X onerror=\u0061lert(1)>
```
## POC / Steps to Reproduce
1. Create an account at the `https://community.pwnedbox.site/` login witht the appropriate credentials.
2. Navigate to the `Join the discussion` section and input the payload to verify if the same is executed and reflected in browser.
   <img width="1920" height="1080" alt="SCR-20261130-cnxw" src="https://github.com/user-attachments/assets/d9f5df59-7ef3-49db-8768-9a046813cd76" />
   <img width="960" height="540" alt="SCR-20261130-cnyn" src="https://github.com/user-attachments/assets/73387227-115c-48da-adb9-168696cdde59" />

3. Submit the discussion post and reload the page. The payload persists and executes in the community origin for every viewer of the thread.

4. Deliver the discussion thread URL to a victim via phishing, malicious link, or social engineering; upon opening the link, the payload executes in the victim's browser origin without any user interaction beyond clicking the link.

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
