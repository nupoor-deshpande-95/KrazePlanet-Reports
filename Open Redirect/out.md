## Title
Unauthenticated Open Redirect via `url` parameter Allows Phishing and Credential Theft

## OWASP - Vulnerability
OWASP Top 10 2025 - A01 Broken Access Control

## Description
An open redirect exists at `https://out.pwnedbox.site/`. The `url` parameter is accepted and used as the redirect destination without validation against an allowlist of trusted domains. An attacker can craft a link on the trusted pwnedbox.site domain that redirects victims to an arbitrary external site, such as evil.com.

## Vulnerable Endpoint
`https://out.pwnedbox.site/`

## Payload Used
```
  /?url=https://evil.com
```
## POC / Steps to Reproduce
1. Interact with the lab at `https://out.pwnedbox.site/` and click on the `Visit Page` button to observe the behaviour.
  - Here we identify the `url` parameter which may be prone to redirect.
  <img width="960" height="540" alt="SCR-20261201-bcxb" src="https://github.com/user-attachments/assets/d2f74d3e-a259-4937-b38e-d1a08ab1f55e" />
  <img width="960" height="540" alt="SCR-20261201-bczu" src="https://github.com/user-attachments/assets/1bdc4c5b-05f5-4845-b11d-800254042ec4" />

2. Pass the payload to the `url` parameter and we can see in the network tab that a `302` redirect to `evil.com` is possible confirming Open Redirect.
    <img width="960" height="540" alt="SCR-20261201-bded" src="https://github.com/user-attachments/assets/800997be-e8d1-4912-9fd6-8762a2f0234b" />
    <img width="960" height="540" alt="SCR-20261201-bdfy" src="https://github.com/user-attachments/assets/86449116-a4d9-4cdb-b0c3-da8010d617b5" />
    
3. Craft a weaponized link (e.g., `https://out.pwnedbox.site/?url=https://evil.com/login`) and deliver it to a victim via phishing, malicious link, or social engineering. Because the link begins with the trusted pwnedbox.site domain, victims are more likely to trust and click it.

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
