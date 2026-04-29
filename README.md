# 🧱 OSI Layer Attacks & Defense Guide

This repository maps common cyber attacks to their respective OSI layers, along with defense mechanisms and tools.

---

## 🗂️ Quick Reference Table

| Layer | Protocol/Example | Common Attacks | Defense & Tools |
|-------|----------------|----------------|------------------|
| **7. Application** | HTTP, DNS, SMTP, FTP | SQLi, XSS, HTTP Flood, Slowloris, Session Hijacking | WAF, Input Validation, Rate Limiting, IDS/IPS |
| **6. Presentation** | SSL/TLS, MIME, JPEG | SSL Downgrade, Malicious Encoding | TLS 1.2+, HSTS, Disable Weak Ciphers |
| **5. Session** | NetBIOS, RPC, SCP | Session Fixation, Replay Attack, MITM | Regenerate Session ID, Secure Cookies, Timeouts |
| **4. Transport** | TCP, UDP | SYN Flood, UDP Flood, Port Scanning | SYN Cookies, Stateful Firewall, Rate Limiting |
| **3. Network** | IPv4, IPv6, ICMP, BGP | IP Spoofing, ICMP Flood, BGP Hijacking | ACLs, Ingress/Egress Filtering, IPsec, BGP Authentication |
| **2. Data Link** | Ethernet, ARP, MAC | ARP Spoofing, MAC Flooding, DHCP Spoofing | DAI, DHCP Snooping, Port Security |
| **1. Physical** | Cables, Radio, Hubs | Eavesdropping (Sniffing), Jamming, Hardware Tampering | Full-Disk Encryption, Access Control, Faraday Cages |

---

## 🛡️ Detailed Attack & Defense (Layer-wise)

### 🔹 Layer 7 – Application
- **Attacks**: SQL injection, XSS, brute force login, Slowloris, session hijacking  
- **Defense**: WAF, input validation, rate limiting, secure session management, patch management  
- **Tools**: Burp Suite, ModSecurity (WAF), Cloudflare

### 🔹 Layer 6 – Presentation
- **Attacks**: SSL/TLS downgrade, malicious encoding (Unicode/URL tricks)  
- **Defense**: Disable SSLv2/v3 & TLS1.0/1.1, enable HSTS, use strong cipher suites  
- **Tools**: SSL Labs, OpenSSL, Certbot

### 🔹 Layer 5 – Session
- **Attacks**: Session fixation, replay attack, session hijacking (MITM)  
- **Defense**: Regenerate session ID after login, set `HttpOnly` & `Secure` flags, short session timeout  
- **Tools**: Burp Suite, OWASP ZAP

### 🔹 Layer 4 – Transport
- **Attacks**: SYN flood, UDP flood, port scanning  
- **Defense**: SYN cookies, rate limiting, stateful firewall, intrusion detection  
- **Tools**: iptables, nftables, Snort, Zeek

### 🔹 Layer 3 – Network
- **Attacks**: IP spoofing, ICMP (ping) flood, BGP hijacking  
- **Defense**: Ingress/egress filtering, ACLs, IPsec, BGP route authentication  
- **Tools**: Wireshark, tcpdump, iptables

### 🔹 Layer 2 – Data Link
- **Attacks**: ARP spoofing, MAC flooding, rogue DHCP server  
- **Defense**: Dynamic ARP Inspection (DAI), DHCP snooping, port security, network segmentation (VLANs)  
- **Tools**: Wireshark, Ettercap, Cain & Abel

### 🔹 Layer 1 – Physical
- **Attacks**: Eavesdropping (sniffing), signal jamming, hardware implants  
- **Defense**: Full-disk encryption (FDE), strict access control, tamper seals, cybersecurity audits  
- **Tools**: Faraday bags, CCTV, access logs

---

## 🧠 Why This Matters for a Junior Pentester/SOC Analyst

Understanding the OSI model helps you:
- 🔹 Quickly identify where an attack is occurring
- 🔹 Choose the right defense strategy
- 🔹 Communicate clearly with your team (common framework)

> **Security is like an onion — layers protect the core.**

---

## 🔗 References & Labs
- TryHackMe: OSI Model & Security Rooms

## 📌 About This Repo

I created this guide as part of my cybersecurity learning journey while transitioning from **Mechanical Design** to **Cybersecurity**. It’s my reference for understanding attacks from a layered defense perspective.

---

**Author**: Vrushabh Anil Purvat
**Date**: April 2026

> ⭐ If this repo helped you understand OSI security mapping, give it a star!
