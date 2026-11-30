## Title
Unauthenticated Open Redirect via double slash `//` Allows Phishing and Credential Theft

## OWASP - Vulnerability
OWASP Top 10 2025 - A01 Broken Access Control

## Description
An open redirect exists at `https://links.pwnedbox.site/`. When a user visits a path beginning with two slashes followed by an external domain, the application redirects the browser to that domain. For example, the path //evil.com is interpreted as a protocol-relative destination. Although the crafted link begins with the application’s domain, the browser ultimately navigates to evil.com. This allows an attacker to use the trusted domain as the starting point of a link leading to an external website.


## Vulnerable Endpoint
`https://links.pwnedbox.site/`

## Payload Used
```
  /?url=evil.com
```
## POC / Steps to Reproduce
1. Interact with the lab at `https://links.pwnedbox.site/` and input the double `//` payload as shwon below.
    <img width="960" height="540" alt="SCR-20261201-baeg" src="https://github.com/user-attachments/assets/05bc4c72-3a12-4892-af41-138369b88a77" />

2. Observe that in the Network tab it shows a `302` redirect to `evil.com` confirm Open Redirect.
    <img width="960" height="540" alt="SCR-20261130-upyn" src="https://github.com/user-attachments/assets/90f3eec4-9d13-4683-9ca6-fdca6d8624f0" />
        
3. Craft a weaponized link (e.g., `https://links.pwnedbox.site//https://evil.com/login`) and deliver it to a victim via phishing, malicious link, or social engineering. Because the link begins with the trusted pwnedbox.site domain, victims are more likely to trust and click it.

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
