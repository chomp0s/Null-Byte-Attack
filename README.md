# 🛡️ Null Byte Injection in OWASP Juice Shop

This repository contains a Proof of Concept (PoC) for a High-severity Null Byte Injection vulnerability found in OWASP Juice Shop, allowing the bypass of file extension filters.

## 🎯 Vulnerability Details

*   **Target:** OWASP Juice Shop
*   **Endpoint:** `GET /ftp/coupons_2013.md.bak`
*   **Type:** Null Byte Injection (Double URL Encoding Bypass)
*   **Severity:** 🟠 High
*   **CWE:** [CWE-626](https://cwe.mitre.org/data/definitions/626.html)
*   **OWASP Top 10:** A01:2025 – Broken Access Control / A05:2025 – Injection

## 📝 Description
The application restricts the download of files in the `/ftp/` directory to `.md` and `.pdf` extensions. However, it fails to sanitize Null Bytes (`%00`) in the file path. By using double URL encoding (`%2500`), an attacker can trick the extension validator into seeing a `.md` file while the underlying file system reads the `.bak` backup file.

## 🚀 Proof of Concept
The full PoC with step-by-step instructions and screenshots is available in the [Null-Byte-Injection-PoC.pdf](./Null-Byte-Injection-PoC.pdf) file.

**Payload used:**
```http
GET /ftp/coupons_2013.md.bak%2500.md
Host: localhost:3000
