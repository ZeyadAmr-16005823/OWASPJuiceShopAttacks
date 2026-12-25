# OWASP Juice Shop — Web Application Security Assessment

> Academic project for Software & Mobile Device Security at the German International University (GIU).

This repository documents a hands-on security assessment of **OWASP Juice Shop**, an intentionally vulnerable web application used for security training. The wider team project investigated client-side and server-side vulnerabilities; this README highlights the two findings I personally worked on and documented.

## My Contributions

### 1. Stored Cross-Site Scripting (XSS) — Content Security Policy (CSP) Bypass

I investigated the profile update functionality, where the **Username** value is stored and rendered again when the profile page is loaded. The default Content Security Policy initially blocked inline script execution. Further testing showed that the **Image URL** field could influence the server-generated CSP header without adequate sanitization. By manipulating that input, I demonstrated that the policy could be weakened and the stored username script could execute when the profile was reloaded.

**Tool used:** Burp Suite Repeater  
**Evidence:** request/response inspection and the resulting browser alert.

![Stored XSS — Burp Suite Repeater evidence](assets/screenshots/stored-xss-burp-repeater.png)

![Stored XSS — browser confirmation](assets/screenshots/stored-xss-confirmation.png)

### 2. OS Command Injection

I tested the profile update endpoint on a **local OWASP Juice Shop instance**. By intercepting the profile update request, I demonstrated that the username input was evaluated through a server-side command-execution path. The command output was then reflected in the profile page, confirming that user-controlled input could reach operating-system command execution.

**Tools used:** OWASP Juice Shop (local instance), Burp Suite Proxy  
**Evidence:** intercepted `POST /profile` request and the resulting output displayed on the profile page.

![OS Command Injection — Burp Suite Proxy evidence](assets/screenshots/os-command-injection-burp-proxy.png)

![OS Command Injection — profile output](assets/screenshots/os-command-injection-output.png)

## Tools & Environment

- OWASP Juice Shop — local training instance
- Burp Suite — Repeater and Proxy
- Web browser

## Key Security Takeaways

- Build Content Security Policy headers on the server from a fixed, trusted policy; never allow user-controlled fields to modify security directives.
- Encode or sanitize stored user input when rendering it in a page.
- Do not pass user-controlled input to operating-system commands or shell execution functions.
- Where command execution is genuinely required, prefer APIs that avoid invoking a shell, validate arguments with a strict allowlist, and run the application with least privilege.

## Scope & Responsible Use

All testing documented here was performed against a **local OWASP Juice Shop lab instance** for educational purposes. These techniques should only be tested on applications and systems for which you have explicit authorization.

## Acknowledgment

OWASP Juice Shop is an intentionally vulnerable training application. This repository is an academic write-up of selected findings, not a modification or endorsement of the Juice Shop project itself.
