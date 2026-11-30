## Title
Unauthenticated Open Redirect via `url` Parameter Allows Phishing and Credential Theft

## OWASP - Vulnerability
OWASP Top 10 2025 - A01 Broken Access Control

## Description
An Open Redirect vulnerability exists in the redirect service at `https://redirect.pwnedbox.site/`. The `url` parameter is accepted and used as the redirect destination without validation against an allowlist of trusted domains. An attacker can craft a link on the trusted `pwnedbox.site` domain that redirects victims to an arbitrary external site, such as evil.com.

## Vulnerable Endpoint
`https://redirect.pwnedbox.site/`

## Payload Used
```
  /?url=evil.com
```
## POC / Steps to Reproduce
1. Scanning the lab URL `https://redirect.pwnedbox.site/` for an extended attack surface reveals the `URL` parameter.
    <img width="615" height="120" alt="Screenshot 2026-11-30 at 11 36 44 PM" src="https://github.com/user-attachments/assets/35456f40-5774-439f-8dcf-3b43d44242c6" />

2. Pass the payload and observe the network tab.
  - Here it shows a `302` redirect to `evil.com` confirming Open Redirect.
     <img width="960" height="540" alt="SCR-20261130-ujjm" src="https://github.com/user-attachments/assets/3926b546-c3fc-4810-b7be-c0aef4d9a028" />
     <img width="960" height="540" alt="SCR-20261130-ujqe" src="https://github.com/user-attachments/assets/a283349f-3cf7-4684-ad1d-67696924100e" />
        
3. Craft a weaponized link (e.g., `https://redirect.pwnedbox.site/?url=https://evil.com/login`) and deliver it to a victim via phishing, malicious link, or social engineering. Because the link begins with the trusted pwnedbox.site domain, victims are more likely to trust and click it.

4. Upon opening the link, the victim is redirected to the attacker-controlled site, which can impersonate a login page and harvest credentials.

## Impact / Risk
1. An attacker can abuse the trusted domain to make phishing links appear legitimate.
2. Victims can be redirected to credential-harvesting or malware-distribution sites.
3. The vulnerability undermines trust in the `pwnedbox.site` domain and can be chained with other attacks.

## Recommendation
1. Never trust any user input. Treat the `url` parameter as untrusted.
2. Validate the redirect destination against an allowlist of trusted domains and reject all others.
3. Use relative paths or server-side redirect maps instead of accepting arbitrary URLs.
4. Show an interstitial warning page before redirecting to external domains, and log redirect attempts for monitoring.
