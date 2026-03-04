 Introduction to Web Application Security

 Project Overview

This project is part of the **Cyber Security Internship – Task 2** and focuses on understanding **common web application vulnerabilities** through hands-on testing.

An intentionally vulnerable application (**WebGoat**) was analyzed using **OWASP ZAP** on **Kali Linux** to identify, exploit, and understand real-world web security issues such as **SQL Injection, Cross-Site Scripting (XSS), and Cross-Site Request Forgery (CSRF)**.

This lab simulates the practical work performed by **SOC analysts, penetration testers, and application security engineers**.

---

 Objective

The main objectives of this project are to:

* Understand how common web vulnerabilities occur
* Learn how attackers exploit insecure web applications
* Gain hands-on experience with OWASP ZAP
* Analyze vulnerability impact and mitigation techniques
* Improve awareness of secure web application development

---

Tools & Environment

* **Operating System:** Kali Linux
* **Vulnerable Application:** WebGoat
* **Security Tool:** OWASP ZAP (Zed Attack Proxy)
* **Browser:** Firefox / Chromium
* **Deployment Method:** Docker (for WebGoat)

---

 Environment Setup

 WebGoat Setup

* WebGoat was deployed locally on Kali Linux using Docker
* WebGoat runs on port **8080**
* Accessed via browser:

```
http://localhost:8080/WebGoat
```

Using Docker ensures a safe, isolated environment for vulnerability testing.

---

 OWASP ZAP Setup

* OWASP ZAP was launched from Kali Linux
* Configured as an **intercepting proxy** and **vulnerability scanner**
* Since WebGoat uses port 8080, ZAP was configured to run on **port 8081**

---

 Vulnerability Scanning Process

* OWASP ZAP was configured with the target URL:

```
http://localhost:8080/WebGoat
```

* Automated (Active) Scan was performed
* ZAP crawled the application and identified vulnerabilities

---

 Vulnerability Analysis

1. SQL Injection (SQLi)

**Description:**
SQL Injection occurs when user input is not properly validated and is directly included in database queries.

**Observation:**

* Abnormal input in WebGoat SQL Injection lessons caused unexpected behavior
* OWASP ZAP generated SQL Injection alerts during scanning

**Impact:**

* Authentication bypass
* Unauthorized data access
* Data manipulation

---

2. Cross-Site Scripting (XSS)

**Description:**
XSS allows attackers to inject malicious JavaScript into web pages, which executes in the victim’s browser.

**Observation:**

* ZAP detected *User-controllable HTML element attribute (XSS)*
* User input was reflected without proper sanitization

**Impact:**

* Session hijacking
* Cookie theft
* Phishing attacks

---

3. Cross-Site Request Forgery (CSRF)

**Description:**
CSRF forces authenticated users to perform unwanted actions without their consent.

**Observation:**

* Forged requests were sent while user was logged in
* Application lacked Anti-CSRF tokens
* OWASP ZAP flagged CSRF-related issues

**Impact:**

* Unauthorized account actions
* Privilege misuse
* Account compromise

---

 OWASP ZAP Alert Summary

OWASP ZAP successfully detected multiple vulnerabilities, including:

* SQL Injection
* Cross-Site Scripting (XSS)
* Cross-Site Request Forgery (CSRF)

Alerts were categorized by severity (High, Medium, Low, Informational).

---

 Report Generation

* A detailed vulnerability assessment report was generated using OWASP ZAP
* Report format: **HTML**
* Included vulnerability details, risk levels, and remediation suggestions

---

 Mitigation Techniques

Recommended security measures:

* Use **prepared statements / parameterized queries** to prevent SQL Injection
* Validate and encode user input to mitigate XSS
* Implement **Anti-CSRF tokens** and SameSite cookies
* Follow secure coding standards
* Perform regular security testing

---

 Learning Outcomes

Through this project:

* Common web application vulnerabilities were understood
* Hands-on experience with OWASP ZAP was gained
* Real-world attack scenarios were safely analyzed
* Awareness of secure web application development improved

---

 Ethical Disclaimer

This project was performed **only in a controlled lab environment** using intentionally vulnerable applications. Unauthorized testing of real-world applications is illegal and unethical.

---

 Conclusion

This project successfully demonstrated how insecure input handling and missing security controls can lead to serious web application vulnerabilities. By using **WebGoat** and **OWASP ZAP**, critical issues such as **SQL Injection, XSS, and CSRF** were identified and analyzed, strengthening practical understanding of web application security.

---

**Intern Role:** Cyber Security Intern
**Task:** Introduction to Web Application Security
**Platform:** Kali Linux
**Tools:** WebGoat, OWASP ZAP
