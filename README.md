# OWASP Juice Shop — Web Application Security Assessment

> Academic project for Software & Mobile Device Security at the German International University (GIU).

This repository documents a hands-on security assessment of **OWASP Juice Shop**, an intentionally vulnerable web application used for security training.

The wider team project investigated **10 web application vulnerabilities**, covering both client-side and server-side attacks. This README focuses on the two vulnerabilities I personally investigated and documented.

## My Contributions

### 1. Stored Cross-Site Scripting (XSS) — Content Security Policy (CSP) Bypass

I investigated the profile update functionality, where the **Username** value is stored and rendered again when the profile page is loaded.

The default Content Security Policy initially blocked inline script execution. Further testing showed that the **Image URL** field could influence the server-generated CSP header without adequate sanitization. By manipulating that input, I demonstrated that the policy could be weakened, allowing the stored username script to execute when the profile was reloaded.

**Tool used:** Burp Suite Repeater

**Evidence:**

![Stored XSS — Burp Suite Repeater evidence](<img width="1366" height="768" alt="stored-xss-burp-repeater" src="https://github.com/user-attachments/assets/8f27727d-f8e7-4e8d-a561-4f67e105d694" />)

![Stored XSS — Browser confirmation](<img width="1366" height="768" alt="stored-xss-confirmation" src="https://github.com/user-attachments/assets/499b750d-54a9-4559-8ef2-8106224adce9" />)

---

### 2. OS Command Injection

I tested the profile update endpoint on a **local OWASP Juice Shop instance**.

By intercepting the profile update request, I demonstrated that the username input was evaluated through a server-side command-execution path. The resulting command output was reflected in the profile page, confirming that user-controlled input could reach operating-system command execution.

**Tools used:** OWASP Juice Shop (local instance), Burp Suite Proxy

**Evidence:**

![OS Command Injection — Burp Suite Proxy evidence](<img width="2048" height="1283" alt="os-command-injection-burp-proxy" src="https://github.com/user-attachments/assets/a392f7ab-de6f-4024-b265-bf304161781f" />)

![OS Command Injection — Profile output](<img width="969" height="702" alt="os-command-injection-output" src="https://github.com/user-attachments/assets/466d64a0-87f1-44f3-a8b3-e58c26d36edb" />)

---

## Tools & Environment

- OWASP Juice Shop — Local training instance
- Burp Suite — Repeater and Proxy
- Web browser

## Key Security Takeaways

- Build Content Security Policy headers on the server using a fixed, trusted policy. Never allow user-controlled fields to modify security directives.
- Encode or sanitize stored user input when rendering it in a page.
- Never pass user-controlled input directly to operating-system commands or shell execution functions.
- Where command execution is genuinely required, prefer APIs that avoid invoking a shell, validate arguments using a strict allowlist, and run the application with least privilege.

## Scope & Responsible Use

All testing documented here was performed against a **local OWASP Juice Shop lab instance** for educational purposes.

These techniques should only be tested on applications and systems for which you have explicit authorization.

## Acknowledgment

OWASP Juice Shop is an intentionally vulnerable training application. This repository is an academic write-up of selected findings and does not represent a modification or endorsement of the Juice Shop project itself.
