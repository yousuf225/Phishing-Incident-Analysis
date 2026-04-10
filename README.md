# 🛡️ Phishing Email Analysis Lab

## 📌 Overview

This project demonstrates a hands-on phishing investigation conducted in a simulated Security Operations Center (SOC) environment. The objective was to analyze a suspicious email, identify indicators of compromise (IOCs), and determine whether the email was malicious.

---

## 🎯 Objectives

* Analyze email headers and metadata
* Identify spoofing techniques
* Validate authentication mechanisms (SPF, DKIM, DMARC)
* Extract and investigate IP addresses
* Identify phishing indicators
* Document findings in an incident report

---

## 🧰 Tools & Technologies

* Email client (`.eml` analysis)
* Header analyzer tools
* IP reputation lookup services
* WHOIS / DNS lookup
* Web-based threat intelligence platforms

---

## 🔍 Analysis Performed

### 1️⃣ Email Header Analysis

* Extracted full email headers
* Reviewed the **"Received" chain** to trace the email path
* Identified originating IP address

---

### 2️⃣ Sender Verification

* Compared **Return-Path** and **From address**
* Identified mismatch indicating possible spoofing

---

### 3️⃣ Authentication Checks

* **SPF:** Temperror (failed validation)
* **DKIM:** Not present
* **DMARC:** Temperror

➡️ Indicates weak or failed email authentication

---

### 4️⃣ IP Address Investigation

* Extracted sender IP from headers
* Identified hosting provider (cloud/VPS)
* Checked IP reputation using threat intelligence tools

---

### 5️⃣ Indicators of Compromise (IOCs)

* Suspicious sender domain
* Failed authentication results
* Cloud-hosted IP (possible attacker infrastructure)
* Social engineering characteristics

---

## ⚠️ Findings

* Email failed authentication checks (SPF/DKIM/DMARC)
* Originated from a cloud-based server (suspicious usage)
* Evidence of spoofing and phishing characteristics
* High likelihood of phishing attempt

---

## 🧠 MITRE ATT&CK Mapping

| Technique                | ID    |
| ------------------------ | ----- |
| Phishing                 | T1566 |
| Phishing for Information | T1598 |

---

## 📁 Project Structure

```id="str1"
Phishing_Lab/
│
├── Evidence/
│   ├── email_headers.txt
│   ├── ip_analysis.png
│   └── screenshots/
│
├── Report/
│   └── phishing_incident_report.docx
│
└── README.md
```

---

## 🚀 Key Skills Demonstrated

* Email header analysis
* Threat intelligence usage
* IOC identification
* Incident documentation
* Security analysis and investigation

---

## 📄 Conclusion

The analyzed email exhibits multiple phishing indicators, including failed authentication mechanisms, suspicious sender details, and use of cloud infrastructure. The email is classified as **malicious phishing**.

---

## 📌 Notes

This project is intended for educational purposes and demonstrates practical SOC analyst skills in phishing detection and analysis.
