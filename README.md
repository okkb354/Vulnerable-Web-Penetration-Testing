# Web Application Penetration Testing Report 🛡️💥

## Project Overview
This repository documents a practical penetration testing and web assessment lab focused on active host identification, service enumeration, and vulnerability discovery within a local area network (LAN) environment. 

The targeted infrastructure involves an attacking machine and a target server configured in NAT network mode to simulate a realistic internal network environment.

## Penetration Testing Lifecycle & Methodology

### 1. Host Discovery & Network Scanning
* **Reconnaissance:** Utilized network scanning and packet capture tools to analyze ARP Request/Reply packets and identify active hosts within the subnet (`192.168.127.0/24`).
* **Target Identification:** Verified target machine properties and successfully mapped the local subnet topology to isolate the vulnerable server.

### 2. Service & Port Enumeration
* **Port Scanning:** Executed advanced `nmap` scans to discover open ports, service versions, and OS details (`OpenSSH 7.2p2` on port 22, and `Apache httpd 2.4.18` running on ports 80 and 8007).
* **Web Reconnaissance:** Accessed the web server via HTTP to confirm accessibility and analyze the attack surface of the discovered applications (`StoreEase Storage Leasing Portal`)[cite: 11].

### 3. Web Content Discovery (Directory Brute-Forcing)
* **Directory Enumeration:** Conducted brute-forcing against the web server using `dirb` alongside common wordlists to map out hidden directories[cite: 11].
* **Vulnerability Assessment:** Discovered multiple information disclosure flaws due to weak access control and misconfigured directory listing permissions[cite: 11]. Exposed paths included:
  * `/admin` (containing sensitive backend PHP scripts like `dashboard.php`, `approve.php`, and `uploads.php`)[cite: 11].
  * `/documents` (exposing configuration files)[cite: 11].
  * `/includes` (revealing internal system files)[cite: 11].

### 4. Decoding & Data Analysis
* **Source Code Inspection:** Analyzed HTML source code using browser developer tools to look for hidden inputs, links, and encoded strings[cite: 11].
* **Cipher Decoding:** Successfully decoded hidden strings and instructions using decoding techniques, including Base32 and Morse Code translators, leading to capturing the final challenge flags (`Flag 5` exposed via system information page)[cite: 11].

## Key Vulnerabilities Exposed
* **Information Disclosure:** Unauthenticated access to system configuration data and internal files[cite: 11].
* **Weak Access Control:** Publicly accessible administrative and inclusion directories due to misconfigured server permissions[cite: 11].

---
*Disclaimer: This assessment was performed in a fully isolated academic sandbox environment solely for educational and authorized penetration testing training.*
