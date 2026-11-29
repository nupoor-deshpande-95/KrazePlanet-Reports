## Title
Authenticated Stored XSS in Community `Event` Creation Allows Arbitrary JavaScript Execution


## OWASP - Vulnerability
OWASP Top 10 2025 - A05 Injection

## Description
A Stored Cross-Site Scripting (`XSS`) vulnerability exists in the Create Community Event feature at `https://community.pwnedbox.site/`. User input submitted when creating an event is rendered without context-aware output encoding. A mixed-case `<ImG>` tag with an `onerror` handler executes arbitrary JavaScript in the community origin for every viewer of the event.


## Vulnerable Endpoint
`https://articles.pwnedbox.site/`

## Payload Used
```
  cybrnoob'"<><ImG srC=X onerror=alert(1)>
  cybrnoob'"<><ImG srC=X onerror=\u0061lert(1)>
```
## POC / Steps to Reproduce
1. Create an account at the `https://articles.pwnedbox.site/` login witht the appropriate credentials.
2. Navigate to the `Create Community Event` section and input the payload to verify if the same is executed and reflected in browser.
    <img width="960" height="540" alt="SCR-20261130-cxca" src="https://github.com/user-attachments/assets/c6611884-9546-4487-ba45-a36fd857f6be" />
    <img width="960" height="540" alt="SCR-20261130-cxgd" src="https://github.com/user-attachments/assets/4822f355-f6d6-4077-918c-c61651324eab" />
    <img width="960" height="540" alt="SCR-20261130-cycp" src="https://github.com/user-attachments/assets/1ecc3c87-c134-469e-a0f6-cce570aa3c15" />

3. Submit the Event post and reload the page. The payload persists and executes in the community origin for every viewer of the thread.
    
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
