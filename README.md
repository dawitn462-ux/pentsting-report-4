# 🏥 Mediroza General Hospital — External Black-Box Penetration Test

**Networkwalks Cybersecurity & Ethical Hacking Internship — Week 4 Capstone Project**

![Status](https://img.shields.io/badge/engagement-authorised-success)
![Scope](https://img.shields.io/badge/scope-black--box-blue)
![Severity](https://img.shields.io/badge/critical%20findings-3-red)

> ⚠️ **Disclaimer:** `medirozahospital.com` is a fictional training target provided and authorised by **Networkwalks** for this internship exercise. All testing was performed in a controlled environment with written permission, strictly for educational purposes. No real organisation, patient, or individual is represented. These techniques must never be used against any system without explicit written authorisation.

---

## 📋 Engagement Summary

| Item | Detail |
|---|---|
| **Client** | Mediroza General Hospital (training target) |
| **Target** | `https://medirozahospital.com` |
| **Assessment type** | External black-box penetration test |
| **Authorisation** | Written permission granted by Networkwalks |
| **Platform** | Kali Linux |
| **Objective** | Identify weaknesses that could expose patient records, staff data, and shareholder information |

### TL;DR

A manual SQL injection authentication bypass on the patient portal led to a full chain of exposure: three confidential patient pathology reports, a leaked database backup containing staff salary and national ID data, and weak PDF encryption that fell to `hashcat` in seconds using the `rockyou.txt` wordlist. One automated SQLi scan and one brute-force enumeration attempt **did not** produce results — details below, because an honest report documents dead ends as well as hits.

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| `nmap` | Port/service scan and version detection |
| `whois` | Domain registration lookup |
| `whatweb` | Web technology fingerprinting |
| `nslookup` / `dnsrecon` | DNS resolution and record enumeration |
| `wafw00f` | Web Application Firewall detection |
| `gobuster` | Dictionary-based directory brute-forcing |
| `dirb` | Secondary directory enumeration |
| Manual SQL injection | Authentication logic testing |
| `sqlmap` | Automated SQL injection testing |
| Online PDF-hash extractor (pdf2john/pdf2hashcat format) | Extract crackable hash from encrypted PDFs |
| `hashcat` (`rockyou.txt`) | Offline password recovery |

---

## 🔍 Methodology

1. **Reconnaissance** — passive and active footprinting of the domain and web stack.
2. **Enumeration** — directory/file discovery to map the attack surface.
3. **Exploitation** — authentication bypass via SQL injection.
4. **Post-exploitation / data extraction** — retrieval of patient reports and a database backup.
5. **Password recovery** — cracking PDF encryption on retrieved documents.
6. **Reporting** — risk classification and remediation guidance.

**Recon evidence:**

![nmap scan](screenshots/01-nmap-scan.png)
![whois lookup](screenshots/03-whois.png)
![whatweb fingerprinting](screenshots/04-whatweb.png)
![nslookup and dnsrecon](screenshots/05-nslookup-dnsrecon.png)
![wafw00f WAF detection](screenshots/06-wafw00f.png)

---

## 🧭 Findings

### Finding 1 — SQL Injection → Authentication Bypass (Patient Portal)
**Severity: 🔴 Critical** · **Status: Confirmed, exploited**

The patient portal login (`/patient/login.php`) failed to sanitise user input. Submitting `admin'--` in the username field (password left arbitrary) bypassed authentication entirely and logged in as an administrative/first user account.

```
Username: admin'--
Password: ********
```

This granted direct access to `/patient/portal.php`, which listed three real-looking patient lab reports.

**Evidence:**

![SQL injection bypass on patient login](screenshots/12-sql-injection-patient-login.png)
![Patient portal reports after bypass](screenshots/13-patient-portal-reports.png)

---

### Finding 2 — Information Disclosure via `robots.txt` and Open Directory Listings
**Severity: 🟠 High** · **Status: Confirmed**

`robots.txt` disclosed three sensitive paths the developers intended to hide from search engines: `/patient/`, `/staff/`, and `/old/`. Ironically, `robots.txt` is public by design — disallowing a path here only reveals it exists to anyone who checks the file. None of the three paths enforced access control, and `/old/` and `/patient/` both returned **directory listings** instead of a 403/404.

```
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/
```

**Evidence:**

![robots.txt disclosure](screenshots/08-robots-txt.png)
![/old/ directory listing](screenshots/09-old-directory-listing.png)
![/patient/ directory listing](screenshots/11-patient-directory-listing.png)

---

### Finding 3 — Exposed Database Backup with Staff PII and Salary Data
**Severity: 🔴 Critical** · **Status: Confirmed**

The `/old/` directory listing exposed `mediroza_db_backup_2019.sql` — a full SQL dump of the `mediroza_hr` database, downloadable with no authentication. The `staff` table contained full names, job titles, departments, emails, phone numbers, national ID numbers, and monthly salaries (ZAR) for hospital employees.

**Evidence:**

![Database backup staff table (sensitive columns redacted)](screenshots/10-db-backup-staff-table.png)

*(email / phone / national ID / salary columns are redacted in the screenshot above for public sharing.)*

---

### Finding 4 — Exposure of Confidential Patient Lab Reports
**Severity: 🔴 Critical** · **Status: Confirmed**

Chained from Finding 1: the authentication bypass granted access to three encrypted PDF pathology reports (patients referred to here only by report number, consistent with redaction practice for a public write-up). Each contained full test panels, reference ranges, and referring-physician details.

**Evidence:**

![Patient report 1 opened](screenshots/19-patient-report-1-opened.png)
![Patient report 2 opened](screenshots/22-patient-report-2-opened.png)
![Patient report 3 opened](screenshots/25-patient-report-3-opened.png)

---

### Finding 5 — Weak PDF Password Protection
**Severity: 🟠 High** · **Status: Confirmed**

All three retrieved PDFs were password-encrypted, but the passwords were trivially weak. Hashes were extracted in pdf2john/pdf2hashcat format and cracked instantly against `rockyou.txt`:

| File | Crack time | Recovered password |
|---|---|---|
| patient_report_1.pdf | < 5 sec | `123456` |
| patient_report_2.pdf | < 5 sec | `password` |
| patient_report_3.pdf | < 5 sec | `!@#$%^&` |

All three sit in the top of any common-password dictionary — encryption strength here was effectively zero.

**Evidence:**

![PDF hash extraction](screenshots/14-pdf-hash-extraction-1.png)
![Hashcat crack 1 — password 123456](screenshots/17-hashcat-crack-1.png)
![Hashcat crack 2 — password "password"](screenshots/20-hashcat-crack-2.png)
![Hashcat crack 3 — password !@#$%^&](screenshots/23-hashcat-crack-3.png)

---

## ❌ What Didn't Work (documented for completeness)

A good pentest report records negative results too — they show thoroughness and that findings weren't cherry-picked.

| Attempt | Target | Result |
|---|---|---|
| **Automated SQL injection scan** (`sqlmap -u "https://medirozahospital.com/staff/login.php" --data="staff_id=admin&password=admin" --batch --dbs`) | Staff login (`staff_id` POST parameter) | `sqlmap`'s heuristic test reported the parameter **did not appear to be dynamic / injectable**. No injection was confirmed on this endpoint — the successful SQLi in Finding 1 was found manually on the separate **patient** login, not here. This is a useful reminder that automated scanners miss things manual testing catches, and vice versa. |
| **Directory brute-force** (`gobuster dir -u https://medirozahospital.com -w common.txt`) | Web root | Every single guessed path returned an identical `403 Forbidden, Size: 1242` — a custom catch-all error page, not a real signal. Brute-forcing produced no actionable leads; the real disclosures (`/old/`, `/patient/`, `/staff/`) were found via `robots.txt` instead, not the wordlist. |

**Evidence:**

![sqlmap against staff login — not injectable](screenshots/07-sqlmap-staff-login.png)
![gobuster brute-force — uniform 403s](screenshots/02-gobuster-dir-enum.png)

---

## 📊 Risk Summary

| Finding | Severity | Validation |
|---|---|---|
| SQL Injection (auth bypass) | Critical | Exploited |
| `robots.txt` / open directory listings | High | Confirmed |
| Database backup exposure (staff PII) | Critical | Confirmed |
| Patient lab report exposure | Critical | Confirmed |
| Weak PDF password protection | High | Confirmed |
| SQLi on staff portal (automated) | — | Not confirmed / inconclusive |
| Directory brute-force | — | No results |

---

## 🛡️ Remediation Recommendations

- Use parameterised queries / prepared statements on **every** login form, not just the ones tested.
- Remove `/old/` from the web root entirely; backups do not belong in a public-facing directory.
- Disable directory listing (`Options -Indexes`) server-wide.
- Don't rely on `robots.txt` to hide paths — enforce real authentication and authorisation on each one.
- Enforce strong password policies for any document encryption (PDF passwords should be auto-generated, not predictable words).
- Apply least-privilege database accounts and encrypt backups at rest.
- Add logging/alerting for access to `/patient/`, `/staff/`, and any backup-file extensions (`.sql`, `.bak`, `.zip`) on the web root.

---

## 🎓 What I Learned

This project walked through a realistic, end-to-end attack chain — from a single authentication bypass to full sensitive-data exposure — and reinforced that:
- Manual testing still catches what automated scanners miss (and the reverse is also true).
- Low-signal brute-force results are still worth documenting; they rule things out.
- A single weak link (one unsanitised login field) can cascade into multiple critical findings once chained together.

---
Author 
Dawit Nigus 

*Educational project completed as part of the Networkwalks Cybersecurity and Ethical Hacking Internship, Week 4. All activity was performed against an authorised training target in a controlled environment.*
