# 🔍 Splunk Brute Force Detection Lab

## 🎯 Objective
Detect and analyze brute-force login attempts using Windows Event Logs in Splunk.

---

## 🛠 Tools & Technologies
- Splunk SIEM  
- Windows Event Logs (Security Logs)  
- MITRE ATT&CK Framework  

---

## 📥 Data Source
- EventCode 4625 (Failed Login Attempts)

---

## 🔎 Detection Query
```spl
index=main EventCode=4625
