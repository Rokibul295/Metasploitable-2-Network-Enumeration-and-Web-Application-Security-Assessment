# Metasploitable 2 - Network Enumeration and Web Application Security Assessment

A cybersecurity lab project demonstrating network enumeration, service discovery, and web application vulnerability testing against the intentionally vulnerable Metasploitable 2 virtual machine.

## 📌 Project Overview

The objective of this project was to perform basic security assessment activities against a controlled Metasploitable 2 laboratory environment using Kali Linux.

The assessment included:

- Network and service enumeration
- NFS export enumeration
- HTTP service inspection
- HTTP traffic interception using Burp Suite
- DVWA discovery and authentication
- SQL Injection testing
- Reflected Cross-Site Scripting (XSS) testing
- Stored Cross-Site Scripting (XSS) testing
- Documentation of findings and security recommendations

## 🧪 Lab Environment

### Attacker

- OS: Kali Linux
- Browser: Firefox
- Tools:
  - showmount
  - curl
  - Burp Suite

### Target

- OS: Metasploitable 2
- Target IP used during web application testing: `192.168.0.185`
- Web Application: Damn Vulnerable Web Application (DVWA) v1.0.7

> Note: The NFS enumeration was performed against `192.168.0.70` in the lab environment, while the later web application testing used `192.168.0.185`.

## 🔍 Assessment Activities

### 1. NFS Enumeration

The following command was used to enumerate NFS exports:

```bash
showmount -e 192.168.0.70
