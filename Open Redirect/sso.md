## Title
Unauthenticated Open Redirect via `redirect_to` parameter Allows Phishing and Credential Theft

## OWASP - Vulnerability
OWASP Top 10 2025 - A01 Broken Access Control

## Description
An open redirect exists at `https://sso.pwnedbox.site/`. The `redirect_to` parameter is accepted and used as the redirect destination without validation against an allowlist of trusted domains. An attacker can craft a link on the trusted pwnedbox.site domain that redirects victims to an arbitrary external site, such as evil.com.

## Vulnerable Endpoint
`https://sso.pwnedbox.site/`

## Payload Used
```
  /?action=logout&redirect_to=https://facebook.com\@www.tumblr.com
```
## POC / Steps to Reproduce
1. Interact with the lab at `https://sso.pwnedbox.site/` and click on the `Logout` button to observe the behaviour.
  - Here we identify the `redirect_to` parameter which may be prone to redirect.
    <img width="960" height="540" alt="SCR-20261201-blaz" src="https://github.com/user-attachments/assets/2e795abb-9ff6-4cbb-aedf-68b6901f8dfe" />
    <img width="960" height="540" alt="SCR-20261201-blcv" src="https://github.com/user-attachments/assets/3e5d563f-c38c-4f76-a872-f9cda3e3a33a" />

2. Pass the payload to the `redirect_to` parameter and we can see in the network tab that a `302` redirect to `facebook.com` is possible confirming Open Redirect.
    <img width="1920" height="1080" alt="SCR-20261201-bmlr" src="https://github.com/user-attachments/assets/42d8492f-e2d5-4334-8724-0530c64e1f23" />
    <img width="960" height="540" alt="SCR-20261201-bmof" src="https://github.com/user-attachments/assets/e18cacdb-673e-458f-a622-38516625ce74" />

## Impact / Risk
1. An attacker can abuse the trusted domain to make phishing links appear legitimate.
2. Victims can be redirected to credential-harvesting or malware-distribution sites.
3. The vulnerability undermines trust in the `pwnedbox.site` domain and can be chained with other attacks.

## Recommendation
1. Never trust any user input. Treat the `url` parameter as untrusted.
2. Validate the redirect destination against an allowlist of trusted domains and reject all others.
3. Use relative paths or server-side redirect maps instead of accepting arbitrary URLs.
4. Show an interstitial warning page before redirecting to external domains, and log redirect attempts for monitoring.
