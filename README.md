# 🔐 Ethical Hacking Task 02 – Network Scanning & Service Enumeration

## 👤 Author

**Name:** Bhakti Parhad

**Organization:** WHITE BAND ASSOCIATES

**Task:** Ethical Hacking Task 02

**Date:** 30 June 2026

---

# 📌 Objective

The objective of this task was to understand the **Scanning and Enumeration** phase of ethical hacking using **Nmap**. The task involved verifying the Nmap installation, scanning the local machine, detecting service versions, attempting operating system detection, researching common network ports, and analyzing the scan results in a safe and authorized environment.

---

# 🛠️ Tools Used

- Kali Linux
- Nmap (Version 7.98)
- Terminal
- Git
- GitHub
- Microsoft Word / PDF

---

# 📂 Folder Structure

```
Ethical_Hacking_Task_02_Bhakti_Parhad/
│
├── README.md
├── Research_Notes.txt
├── Nmap_Scan_Report.pdf
└── Screenshots/
    ├── 01_Nmap_Installation_Localhost_Service_Scan.png
    └── 02_Nmap_OS_Detection_Aggressive_Scan.png
```

---

# 📖 Tasks Performed

### ✅ Part A – Nmap Installation

Verified that Nmap was installed successfully.

**Command Used**

```bash
nmap --version
```

---

### ✅ Part B – Localhost Scan

Performed a basic scan on the local machine.

**Command Used**

```bash
nmap localhost
```

**Result**

- Localhost was reachable.
- No open TCP ports were detected.

---

### ✅ Part C – Service Version Detection

Performed service version detection.

**Command Used**

```bash
nmap -sV localhost
```

**Result**

- No active services were detected because no open ports were found.

---

### ✅ Part D – Operating System Detection

Attempted operating system fingerprinting.

**Command Used**

```bash
sudo nmap -O localhost
```

**Result**

- OS detection was attempted.
- Nmap reported multiple matching fingerprints and could not uniquely identify the operating system.

---

### ✅ Additional Scan

Performed an aggressive scan for additional information.

**Command Used**

```bash
sudo nmap -A localhost
```

---

# 📊 Scan Summary

| Item | Result |
|------|--------|
| Target | localhost (127.0.0.1) |
| Scan Tool | Nmap 7.98 |
| Host Status | Up |
| Open TCP Ports | 0 |
| Running Services | None Detected |
| Service Versions | None Detected |
| Operating System Detection | Multiple matching fingerprints |

---

# 📚 Topics Researched

- Introduction to Nmap
- Network Scanning
- TCP vs UDP
- Port Scanning Techniques
- Service Enumeration
- Banner Grabbing
- Common Network Ports
- Operating System Fingerprinting
- Vulnerability Assessment Basics
- Network Security Best Practices

---

# 🎯 Learning Outcomes

Through this task, I learned how to:

- Install and verify Nmap.
- Perform basic network scans.
- Scan localhost safely.
- Detect service versions.
- Attempt operating system fingerprinting.
- Understand common network ports.
- Analyze scan results.
- Interpret Nmap output.
- Identify potential security risks.
- Document scan findings professionally.

---

# 📁 Repository Contents

This task folder contains:

- README.md
- Research_Notes.txt
- Nmap_Scan_Report.pdf
- Scan Screenshots

---

# ⚠️ Ethical Considerations

All scanning activities were performed only on an authorized local machine (localhost). No unauthorized systems or public networks were scanned. This task was completed following ethical hacking principles and responsible security practices.

---

# ✅ Conclusion

This task provided practical experience with Nmap and the scanning phase of ethical hacking. I learned how to verify tool installation, perform localhost scans, detect service versions, attempt operating system fingerprinting, and interpret scan results. Although no open ports or running services were detected on my system, the exercise improved my understanding of network reconnaissance, service enumeration, and security assessment. These skills form an essential foundation for penetration testing and defensive cybersecurity.