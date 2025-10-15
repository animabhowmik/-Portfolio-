# -Portfolio-
# WebStrike Lab Incident Response and Web Attack Analysis by CyberDefenders

### **Author:** Anima Bhowmik  
🎓 Master of Technology (Enterprise Systems & Business Analytics)  
🏫 Federation University Australia  
📧 anima.bhowmik93@gmail.com  
📅 Semester 2, 2025  

## 1. Project Title  
**WebStrike Lab Incident Response and Web Attack Analysis by CyberDefenders**

## 2. Summary  

This project demonstrates how the **NIST Incident Response Lifecycle** can be applied to a simulated web-server compromise through the **CyberDefenders WebStrike Lab**.  
The objective was to analyze network traffic in **Wireshark**, identify malicious **HTTP POST upload requests**, isolate the **attacker’s IP address (117.11.88.124)**, and carry out containment and eradication actions using **Linux firewall rules (IPTables)**.  
The WebStrike challenge simulates a realistic **web exploitation scenario**, where attackers use a vulnerable upload feature to inject malicious **PHP payloads**.  
Through packet-capture (PCAP) analysis, HTTP traffic filtering, and firewall enforcement, I successfully detected the intrusion, blocked the attacker, inspected the uploaded file, and removed it — demonstrating a complete **incident-response lifecycle** from **detection and analysis to recovery**.  
The project highlights essential skills in **network forensics**, **system hardening**, and **SOC-style investigative methods**.

## 3. Introduction  

**CyberDefenders WebStrike Lab** is an online cybersecurity platform that provides practical simulations of real-world cyber incidents.  
It enables learners to gain experience in **threat detection**, **packet analysis**, and **incident handling**.  
I selected this platform as it combines practical SOC-style exercises with the theoretical framework of the **NIST Computer Security Incident Handling Guide**.  
The WebStrike challenge focuses on identifying a web-based intrusion through packet capture, training learners to use **Wireshark** and **Linux tools** to detect, analyze, and prevent cyber threats.  
This participation bridged my academic understanding with hands-on technical experience in cybersecurity operations.

## 4. Challenge  

The WebStrike challenge emulates a **cyber attacker** uploading a **malicious PHP web shell** through an insecure web-form upload field.  
The task was to **detect and neutralize** this attack by analyzing network traffic captured in the provided `WebStrike.pcap` file.  
This exercise reflects a real-world scenario of detecting unauthorized uploads leading to **remote access, persistence**, or **data exfiltration**.  
It aligns with principles of **network forensics** and **incident response**, allowing me to perform monitoring, containment, and recovery similar to real SOC operations.

## 5. Project Goals & Objectives  

- Detect suspicious HTTP traffic and identify the attacker’s IP.  
- Investigate unauthorized file uploads using packet captures.  
- Enforce containment by blocking attacker IPs through **firewall rules**.  
- Remove malicious files and confirm the system is clean.  
- Apply every stage of the **NIST Incident Response Lifecycle**.  
- Strengthen hands-on skills in **Wireshark**, **Linux**, and **SOC investigation**.

## 6. Methodology  

This project was structured according to the **NIST Incident Response Lifecycle**, consisting of:  
**Preparation – Detection & Analysis – Containment – Eradication – Recovery – Lessons Learned.**

### Step 1: Preparation  
The investigation began by launching the **CyberDefenders WebStrike Lab** in the SOC Analyst Tier-1 virtual environment.  
This cloud-based Ubuntu system (Screenshot 1) provided a secure workspace with *Artifacts* and *Tools* directories (Screenshot 2) containing the `WebStrike.pcap` file and Wireshark.  
The environment ensured a safe and isolated platform for network-forensics investigation. Wireshark was configured and the packet capture was loaded (Screenshot 3).

### Step 2: Detection and Analysis  
Opened the PCAP in Wireshark revealed persistent TCP/HTTP traffic between the attacker **117.11.88.124** and victim **24.49.63.79** (Screenshot 4).  
Using the filters `http` and `http.request.method == "POST"`, I discovered multiple upload requests to `/reviews/upload.php` (Screenshots 5–7).  
The **HTTP Object List** (Screenshots 8–10) exposed uploaded files such as `upload.php`, `admin.php`, `blank.gif`, and `image2.gif` from *shoporoma.com*, confirming malicious uploads disguised as images.  

### Step 3: Containment  
To stop further data exfiltration, I used the Linux terminal to run:  
`sudo iptables -A INPUT -s 117.11.88.124 -j DROP` (Screenshot 8).  
This blocked all inbound connections from the attacker and successfully isolated the infected web server.

### Step 4: Eradication  
After containment, I exported the malicious `upload.php` file and inspected it (Screenshot 11).  
It contained embedded HTML/PHP code masquerading as an “About Us” page (Screenshot 12).  
I then executed `sudo rm upload.php` (Screenshot 14) to remove the threat, eliminating the attacker’s persistence mechanism.

### Step 5: Recovery  
Post-eradication, I verified network stability using the filter `ip.addr == 117.11.88.124` (Screenshot 13).  
No further malicious packets or POST requests were detected, confirming successful containment and restoration of normal services.

### Step 6: Lessons Learned  
The exercise reinforced the importance of **continuous network monitoring**, **secure file-upload validation**, and **web-application firewalls (WAFs)**.  
Documenting every phase—from packet analysis to containment—ensures a valid **forensic chain of custody** and accurate incident reporting.

## 7. Outcomes & Evidence  

Each phase of the incident response was verified through strong screenshot evidence:  

| Screenshot | Description |
|-------------|-------------|
| **1** | CyberDefenders WebStrike Lab interface showing authenticated setup. |
| **2** | Ubuntu virtual desktop confirming safe forensic environment. |
| **3** | “Start Here” folder showing *Artifacts* and *Tools* directories with PCAP file. |
| **4** | `WebStrike.pcap` opened in Wireshark to begin traffic analysis. |
| **5–6** | TCP/HTTP traffic between attacker 117.11.88.124 and victim 24.49.63.79 showing file-upload attempts. |
| **7** | Filtered HTTP POST requests confirming malicious uploads. |
| **8** | IPTables command showing attacker IP successfully blocked. |
| **9** | Export of suspicious PHP file initiating eradication phase. |
| **10** | HTTP Object List showing multiple unauthorized uploads from *shoporoma.com*. |
| **11–12** | Inspection of `upload.php` revealing hidden web shell code. |
| **13** | Network scan showing no further communication with attacker IP. |
| **14** | Final command `sudo rm upload.php` confirming eradication of malicious file. |

✅ These results confirm the complete **incident-response cycle**, backed by robust screenshot evidence demonstrating detection, containment, and recovery.

## 8. Reflection  

The WebStrike Lab offered an excellent opportunity to apply **network forensics**, **incident detection**, and **response** concepts in a real-world simulation.  
Using Wireshark, I learned to capture and filter traffic to identify web-shell uploads leading to compromise.  
Executing **Linux IPTables** commands gave me hands-on experience in containment and eradication, reinforcing my understanding of each **NIST incident-response phase**.  
This task strengthened my analytical and technical abilities essential for a **future SOC analyst**, improving my capacity to interpret network behavior, correlate indicators of compromise, and maintain proper evidence documentation.  
If repeated, I would integrate **NetworkMiner** or **Suricata** for cross-verification and automation to enhance investigation efficiency.  
Overall, this experience connected theory to practice, improved my technical competence, and enhanced my readiness for real-world cybersecurity operations.

## Tags  
`Incident Response` `Wireshark` `CyberDefenders` `Network Forensics` `SOC` `Linux` `IPTables` `Cybersecurity`
