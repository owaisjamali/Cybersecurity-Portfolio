# Cybersecurity-Portfolio
Hands-on Cybersecurity, VAPT and Penetration Testing Lab Reports.

# Web Application Security & Penetration Testing Labs

Prepared by: Muhammad Owais Jamali  
Platform / Tools: Burp Suite Professional (Proxy, Repeater, Intruder, Collaborator, CSRF PoC Generator), Gobuster, Wappalyzer, shcheck.py, Docker, PortSwigger Web Security Academy, DVWA, Local Lab Targets

> Educational / authorized lab testing only. All targets tested were local lab containers or PortSwigger Web Security Academy instances.

---

## Included Reports
- `DVWA_Vulnerability_Report.pdf` — Broken brute-force protection on DVWA login form
- `File_Upload_Vulnerabilities_Report.pdf` — PortSwigger File Upload labs (1–5)
- `DocVault_Pentest_Report---Owais.pdf` — DocVault Document Management Portal (Lab 3)
- `MedVault.pdf` — MedVault Healthcare Patient Portal (Lab 2)
- `VulnCorp.pdf` — VulnCorp Employee Portal (04 Dec 2026)
- `XSS_Labs_Report_Owais.pdf` — PortSwigger XSS labs (1–4)
- `SSRF_Labs_Report -- Owais.pdf` — PortSwigger SSRF labs (1–5)
- `CSRF_Labs_Report -- Owais.pdf` — PortSwigger CSRF labs (1–4)
- `Access_Control_Labs_Report --- Owais.pdf` — PortSwigger Access Control & 2FA labs (1–14)
- `SQL_Injection_Lab_Report -- Owais.pdf` — PortSwigger SQL Injection labs (1–15)
## Included Reports

| # | Report | Target / Platform | Key Focus |
|---|--------|-------------------|-----------|
| 1 | [DVWA Vulnerability Report](https://github.com/owaisjamali/Cybersecurity-Portfolio/blob/main/DVWA_Vulnerability_Report.pdf) | DVWA (`localhost:8081`) | Broken brute-force protection on login form |
| 2 | [DVWA Report (Extra Copy)](https://github.com/owaisjamali/Cybersecurity-Portfolio/blob/main/DVWA...pdf) | DVWA | Additional DVWA lab report |
| 3 | [File Upload Vulnerabilities](https://github.com/owaisjamali/Cybersecurity-Portfolio/blob/main/File_Upload_Vulnerabilities_Report.pdf) | PortSwigger Labs (1–5) | RCE, Content-Type/extension bypass, path traversal |
| 4 | [DocVault Pentest Report](https://github.com/owaisjamali/Cybersecurity-Portfolio/blob/main/DocVault_Pentest_Report---Owais.pdf) | DocVault (Lab 3) | Directory listing, info disclosure, SQLi, XSS, session swap, file upload |
| 5 | [MedVault Pentest Report](https://github.com/owaisjamali/Cybersecurity-Portfolio/blob/main/MedVault.pdf) | MedVault (Lab 2) | Outdated jQuery, missing rate limiting, session fixation, SQLi, SSRF, CSRF |
| 6 | [VulnCorp Pentest Report](https://github.com/owaisjamali/Cybersecurity-Portfolio/blob/main/VulnCorp.pdf) | VulnCorp (`localhost:8880`) | Headers, SSL/TLS, IDOR, stored XSS, SQLi, blind SSRF, file upload |
| 7 | [Access Control & 2FA Labs](https://github.com/owaisjamali/Cybersecurity-Portfolio/blob/main/Access_Control_Labs_Report%20---%20Owais.pdf) | PortSwigger Labs (1–14) | Privilege escalation, IDOR, header bypasses, 2FA logic flaws |
| 8 | [CSRF Labs](https://github.com/owaisjamali/Cybersecurity-Portfolio/blob/main/CSRF_Labs_Report%20--%20Owais.pdf) | PortSwigger Labs (1–4) | Token validation, non-session cookie tying, Referer bypasses |
| 9 | [SQL Injection Labs](https://github.com/owaisjamali/Cybersecurity-Portfolio/blob/main/SQL_Injection_Lab_Report%20--%20Owais.pdf) | PortSwigger Labs (1–15) | Auth bypass, UNION extraction, blind boolean/error/time-based SQLi |
| 10 | [Pentester Labs Report](https://github.com/owaisjamali/Cybersecurity-Portfolio/blob/main/Pentester_Labs_Report%20--%20Owais.pdf) | PentesterLab | Reconnaissance / lab exercises |
| 11 | [PortSwigger Lab Report](https://github.com/owaisjamali/Cybersecurity-Portfolio/blob/main/PortSwigger_Lab_Report_Owais.pdf) | PortSwigger Academy | Additional PortSwigger lab documentation |
| 12 | [SSRF Labs](https://github.com/owaisjamali/Cybersecurity-Portfolio/blob/main/SSRF_Labs_Report%20--%20Owais.pdf) | PortSwigger Labs (1–5) | Local/back-end SSRF, filter bypasses, blind OOB callbacks |
| 13 | [XSS Labs](https://github.com/owaisjamali/Cybersecurity-Portfolio/blob/main/XSS_Labs_Report_Owais.pdf) | PortSwigger Labs (1–4) | Reflected HTML/JS/attribute bypasses, stored anchor XSS |

---

## 1. DVWA Vulnerability Assessment Report
- **Target:** `http://localhost:8081/login.php` (Docker container mapped to `8081:80`, security level: `low`)
- **Finding — Broken Brute-Force Protection on Login Form:** No account lockout, throttling, delay, or CAPTCHA. Verified via Burp Proxy, Repeater (`username`, `password`, `Login`, `user_token`), and Intruder (single-position and cluster bomb attacks; `admin` stood out with status `200` and length `1901` vs `337`/`302` rejections).
- **Remediation:** Account lockout, progressive delays/rate limiting, CAPTCHA after failures, and authentication monitoring.

---

## 2. File Upload Vulnerabilities (PortSwigger Labs 1–5)
1. **Remote Code Execution via Web Shell Upload:** Direct upload of PHP payload reading `/home/carlos/secret` via `/files/avatars/`.
2. **Content-Type Restriction Bypass:** Changed `Content-Type` to `image/jpeg` for `exploit.php`.
3. **Path Traversal:** Used `..%2fexploit.php` to escape `avatars/` and execute from `/files/exploit.php`.
4. **Extension Blacklist Bypass:** Uploaded `.htaccess` (`AddType application/x-httpd-php .abcdh`) followed by `exploit.abcdh`.
5. **Obfuscated File Extension:** Used null-byte obfuscation (`exploit.php%00.jpg`) stored as `exploit.php`.
- **Remediation:** Server-side allow-lists with magic-byte validation, renaming files, blocking `.htaccess`/script execution in upload directories, and storing outside web root.

---

## 3. DocVault Penetration Testing Report (Lab 3)
- **Target:** `https://192.168.239.135`
- **Findings:**
  1. **Directory Listing Enabled (Medium):** `/backup/` exposed `users.bak` and `config.bak`.
  2. **Information Disclosure — `config.bak` (High):** Exposed SQLite path, upload MIME rules, `5/minute` rate limit, and `sha256` password hashing.
  3. **Exposed Credentials / PII — `users.bak` (Critical):** Exported 5 user records (usernames, GUIDs, emails, departments, phones).
  4. **SQL Injection — Document Search (Critical):** `/search` bypassed filtering with `admin' OR '1'='1' --`.
  5. **Version Disclosure (Low):** Flask 3.1.8, Python, Bootstrap 5.3.2, Bootstrap Icons 1.1.1, jsDelivr.
  6. **Cross-Site Scripting (High):** Reflected/unsanitized `<script>alert(1)</script>` on `/search` and `/feedback`.
  7. **Session Swap (Critical):** Identical signed cookie payload prefix across `/dashboard` requests with different incoming cookies.
  8. **Unrestricted File Upload (Critical):** `/upload` accepted `probe.php` (`application/x-php`).

---

## 4. MedVault Penetration Testing Report (Lab 2)
- **Target:** `http://localhost:8891`
- **Findings:**
  1. **Directory Listing Enabled (Medium):** `/uploads/` and `/media/`.
  2. **Outdated Component (High):** jQuery 2.1.4 (CVE-2020-11022, CVE-2020-11023, CVE-2019-11358, CVE-2015-9251).
  3. **Missing Rate Limiting — OTP/Reset (Critical):** `/forgot-password` and `/verify-otp` brute-forced sequentially in Intruder.
  4. **Version Disclosure (Low):** Apache 2.4.62, PHP 8.3.14, Ubuntu.
  5. **Session Fixation (High):** Session token not regenerated after role change from `patient` to `admin`.
  6. **SQL Injection — Patient Search (Critical):** `/patient/search` dumped records via `admin' OR '1'='1' --`.
  7. **XSS — Admin Feedback (High):** `/admin/feedback`.
  8. **Plaintext Passwords in Admin Dashboard (Critical):** Passwords visible in "All Users" table.
  9. **Blind SSRF (Critical):** `/patient/settings` `avatar_url` triggered out-of-band callbacks to `oastify.com`.
  10. **Unrestricted File Upload (Critical):** `/patient/upload-document` accepted `check.php`.
  11. **CSRF (High):** `/patient/settings` lacked anti-CSRF tokens.

---

## 5. VulnCorp Penetration Testing Report
- **Target:** `https://localhost:8880` (04 Dec 2026)
- **Findings:**
  1. Directory listing enabled (`/backup/`, `/uploads/`, `/temp/`); `robots.txt` & Gobuster path discovery.
  2. Sensitive data exposed in `/backup/` (`phpinfo.php`, `config_backup.txt`, `debug.log`).
  3. Outdated/vulnerable components (jQuery 2.1.4, Apache 2.4.29, PHP 7.2.10).
  4. Stack fingerprinting / version disclosure (Wappalyzer & headers).
  5. Missing current/old password check on password change (`/dashboard/update-profile`).
  6. Missing security headers (`X-Frame-Options`, `X-Content-Type-Options`, `HSTS`, `CSP`, `Referrer-Policy`, `Permissions-Policy`, COEP/CORP/COOP).
  7. Untrusted SSL/TLS certificate (missing SAN, `ERR_CERT_AUTHORITY_INVALID`).
  8. Verbose login error messages enabling username enumeration.
  9. Missing rate limiting on `POST /gateway`.
  10. Missing rate limiting on `POST /reset-password`.
  11. Username enumeration on Forgot Password.
  12. Stored XSS on Company Discussion Board (`"><script>alert('XSS')</script>`).
  13. IDOR on `/api/user/{id}` leaking PII and passwords.
  14. Missing `HttpOnly`, `Secure`, and `SameSite` flags on cookies.
  15. Session not invalidated on logout.
  16. SQL Injection in Search Users (`admin' OR '1'='1' --`).
  17. Blind SSRF in URL Fetcher (`/dashboard/fetch-url`) verified with Collaborator (`oastify.com`).
  18. Unrestricted file upload in Upload CNIC (`probe.php`).
  19. CSRF on `/dashboard/update-profile`.

---

## 6. PortSwigger XSS Labs (1–4)
1. **Reflected XSS into HTML context (nothing encoded):** `<script>alert(1)</script>` in search.
2. **Reflected XSS into JS string (angle brackets encoded):** `'-alert(1)-'` string breakout.
3. **Reflected XSS with most tags/attributes blocked:** Intruder tag discovery + `<body onresize="print()">` triggered via `iframe` on exploit server.
4. **Stored XSS in anchor `href`:** `javascript:alert(1)` in Website field.

---

## 7. PortSwigger SSRF Labs (1–5)
1. **Basic SSRF against local server:** `http://localhost/admin` and `/admin/delete?username=carlos` via `stockApi`.
2. **Basic SSRF against back-end system:** Intruder sweep of `192.168.0.X:8080` found `192.168.0.23`, then accessed `/admin` and deleted `carlos`.
3. **Blacklist filter bypass:** `http://127.0.1/%25%36%31dmin` (double URL-encoding).
4. **Open redirect filter bypass:** `/product/nextProduct?currentProductId=4&path=http://192.168.0.12:8080/admin...`.
5. **Blind SSRF out-of-band detection:** Collaborator (`oastify.com`) URL in `Referer` header.

---

## 8. PortSwigger CSRF Labs (1–4)
1. **Token not tied to user session:** Reused valid CSRF token in auto-submitting PoC form.
2. **Token tied to non-session cookie:** Set `csrfKey` via search `Set-Cookie` reflection and paired with matching `csrf` token.
3. **Referer check skipped when absent:** Added `<meta name="referrer" content="no-referrer">`.
4. **Broken Referer validation:** Used `history.pushState` + `Referrer-Policy: unsafe-url` to embed target domain in `Referer`.

---

## 9. PortSwigger Access Control & 2FA Labs (1–14)
1. Unprotected admin functionality (`/administrator-panel` from `robots.txt`).
2. Unpredictable admin URL leaked in page source (`/admin-hd07eh`).
3. Role controlled by cookie (`Admin=true`).
4. Role modified in profile JSON (`"roleid":2`).
5. Horizontal privilege escalation via `id=carlos`.
6. Unpredictable user IDs (GUID) leaked in blog link.
7. Data leakage in redirect response body.
8. IDOR in chat transcripts (`/download-transcript/1.txt`).
9. Password disclosure in masked form HTML/DOM (`id=administrator`).
10. URL-based access control bypass via `X-Original-Url`.
11. Multi-step process missing access control on a step.
12. Referer-based access control (`/admin-roles`).
13. 2FA simple bypass (direct navigation to `/my-account`).
14. 2FA broken logic (`verify=carlos` cookie + Intruder 4-digit brute force).

---
