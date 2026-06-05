# Vulnerability Assessment Report

## Target Website

testaspnet.vulnweb.com

## Prepared By

Aadith K V

## Assessment Date

05 June 2026

---

# Executive Summary

A passive vulnerability assessment was conducted on the target web application, testaspnet.vulnweb.com, using industry-standard security assessment tools including Nmap, Browser Developer Tools, WhatWeb, and OWASP ZAP.

The objective of this assessment was to identify security weaknesses, information disclosure issues, and missing security controls that could potentially increase the attack surface of the application.

The assessment identified multiple security findings, including missing security headers, absence of Anti-CSRF protection, information disclosure through HTTP response headers, and cookie security configuration weaknesses.

No active exploitation was performed during this assessment. All testing was conducted using passive and non-intrusive techniques.

---

# Scope of Assessment

## Target

http://testaspnet.vulnweb.com

## Assessment Type

Passive Vulnerability Assessment

## Excluded Activities

* Exploitation
* Password attacks
* Denial of Service testing
* Active vulnerability exploitation
* Brute-force attacks

---

# Methodology

The assessment followed a structured approach:

### 1. Reconnaissance

Information gathering was performed using Nmap and WhatWeb to identify exposed technologies and network characteristics.

### 2. HTTP Header Analysis

Browser Developer Tools and cURL were used to analyze HTTP response headers and identify information disclosure and missing security controls.

### 3. Passive Vulnerability Assessment

OWASP ZAP was used to perform passive security analysis without actively attacking the target application.

### 4. Risk Classification

Identified findings were classified according to their potential security impact using Low, Medium, and Informational severity ratings.

---

# Tools Used

| Tool             | Purpose                          |
| ---------------- | -------------------------------- |
| Nmap             | Network reconnaissance           |
| WhatWeb          | Technology fingerprinting        |
| Browser DevTools | Header analysis                  |
| cURL             | HTTP response inspection         |
| OWASP ZAP        | Passive vulnerability assessment |

---

# Assessment Results

## Finding 1: Absence of Anti-CSRF Tokens

### Risk Level

Medium

### Description

Forms within the application do not appear to implement Anti-CSRF protection mechanisms.

### Impact

An attacker may trick an authenticated user into performing unintended actions on the application.

### Recommendation

Implement Anti-CSRF tokens on all forms that perform sensitive operations.

---

## Finding 2: Content Security Policy (CSP) Header Not Set

### Risk Level

Medium

### Description

The application does not define a Content Security Policy (CSP).

### Impact

The absence of CSP increases exposure to Cross-Site Scripting (XSS) attacks.

### Recommendation

Implement a restrictive Content-Security-Policy header to limit executable content sources.

---

## Finding 3: Missing Anti-Clickjacking Header

### Risk Level

Medium

### Description

The application does not implement clickjacking protection.

### Impact

Attackers may embed application pages within malicious websites and manipulate user interaction.

### Recommendation

Implement:

X-Frame-Options: DENY

or

X-Frame-Options: SAMEORIGIN

---

## Finding 4: Cookie Without SameSite Attribute

### Risk Level

Low

### Description

Application cookies do not contain the SameSite attribute.

### Impact

Cross-site requests may unintentionally include authentication cookies.

### Recommendation

Configure cookies using:

SameSite=Lax

or

SameSite=Strict

where appropriate.

---

## Finding 5: Information Disclosure Through Response Headers

### Risk Level

Low

### Evidence

Server: Microsoft-IIS/8.5

X-Powered-By: ASP.NET

X-AspNet-Version: 2.0.50727

### Impact

Attackers can identify server technologies and versions, assisting reconnaissance efforts.

### Recommendation

Remove unnecessary response headers and suppress version disclosure.

---

## Finding 6: Missing X-Content-Type-Options Header

### Risk Level

Low

### Description

The application does not include the X-Content-Type-Options security header.

### Impact

Browsers may perform MIME-type sniffing, increasing the risk of content-type confusion attacks.

### Recommendation

Implement:

X-Content-Type-Options: nosniff

---

## Finding 7: Technology Fingerprinting

### Risk Level

Informational

### Description

Technology fingerprinting identified:

* Microsoft IIS 8.5
* ASP.NET Framework
* Microsoft Visual Studio .NET Components

### Impact

This information may assist attackers during reconnaissance activities.

### Recommendation

Minimize publicly exposed technology information where possible.

---

# Network Assessment Findings

Nmap analysis confirmed that the target host was reachable but ports were filtered.

### Observation

80/tcp filtered http

443/tcp filtered https

### Assessment

The presence of filtering mechanisms indicates firewall or packet-filtering controls that reduce exposure to network reconnaissance.

### Risk Level

Informational

---

# Risk Summary

| Severity      | Count |
| ------------- | ----- |
| Medium        | 3     |
| Low           | 3     |
| Informational | 2     |

---

# Recommendations Summary

Priority actions include:

1. Implement Anti-CSRF protection.
2. Configure a Content Security Policy.
3. Add clickjacking protection headers.
4. Secure cookie attributes.
5. Remove technology disclosure headers.
6. Implement X-Content-Type-Options.
7. Continue maintaining network filtering controls.

---

# Conclusion

The assessment identified several medium and low-risk security issues primarily related to missing security headers, cookie configuration weaknesses, and information disclosure. While no critical vulnerabilities were observed during this passive assessment, addressing the identified findings will improve the application's security posture and reduce exposure to common web-based attacks.

The implementation of recommended security controls will strengthen defense against Cross-Site Scripting (XSS), Cross-Site Request Forgery (CSRF), clickjacking attacks, and reconnaissance-based threat activities.

---

# Evidence Collected

* Nmap Scan Results
* Browser Developer Tools Analysis
* WhatWeb Technology Enumeration
* OWASP ZAP Passive Scan Results
* HTTP Header Analysis
