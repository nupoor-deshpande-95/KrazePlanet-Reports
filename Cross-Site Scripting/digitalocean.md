## Title
Authenticated Stored XSS in `Ticket` Creation Allows Arbitrary JavaScript Execution


## OWASP - Vulnerability
OWASP Top 10 2025 - A05 Injection

## Description
A Stored Cross-Site Scripting (`XSS`) vulnerability exists in the Create Community Event feature at `https://community.pwnedbox.site/`. User input submitted when creating an event is rendered without context-aware output encoding. A mixed-case `<ImG>` tag with an `onerror` handler executes arbitrary JavaScript in the community origin for every viewer of the event.


## Vulnerable Endpoint
`https://digitalocean.pwnedbox.site/`

## Payload Used
```
  cybrnoob'"<><ImG srC=X onerror=alert(1)>
  cybrnoob'"<><ImG srC=X onerror=\u0061lert(1)>
```
## POC / Steps to Reproduce
1. Create an account at the `https://digitalocean.pwnedbox.site/` login witht the appropriate credentials.
2. Navigate to the `Create +` section to create a ticket and input the payload to verify if the same is executed and reflected in browser.
    <img width="1920" height="1080" alt="SCR-20261130-dchl" src="https://github.com/user-attachments/assets/8f460d90-a05d-40af-94dd-6c700b5af7f9" />
    <img width="960" height="540" alt="SCR-20261130-dcjd" src="https://github.com/user-attachments/assets/6043dc6a-7e3f-4ba2-9a63-f04bf78f5e9f" />
    <img width="960" height="540" alt="SCR-20261130-dcos" src="https://github.com/user-attachments/assets/9b4a0afe-840d-45bd-b435-1c1bc9b93294" />

3. Submit the ticket and reload the page. The payload persists and executes in the browser origin for every viewer of the thread.
    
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
