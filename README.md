# Cybersecurity Home Lab

⚠️ Disclaimer: This lab is strictly for educational purposes. All testing is performed in an isolated environment

## Overview

This project documents the design and implementation of a **hands-on cybersecurity home lab** built on a repurposed server. The lab simulates real-world enterprise environments, allowing for both **offensive (red team)** and **defensive (blue team)** security practices.

It is structured to demonstrate practical skills in:

* Threat detection (SIEM)
* Attack simulation (penetration testing)
* Network monitoring (IDS)
* Firewall configuration
* Incident response & reporting

This project is also designed to serve as a **portfolio-ready showcase** for cybersecurity roles.

---

## Lab Architecture

```
                        ┌──────────────────────────┐
                        │     Host Server (HW)     │
                        └────────────┬─────────────┘
                                     │
                             VirtualBox Hypervisor
                                     │
        ┌───────────────┬────────────┴────────────┬───────────────┐
        │               │                         │               │
 ┌────────────┐  ┌───────────────┐       ┌──────────────┐  ┌──────────────┐
 │ Kali Linux │  │ Metasploitable│       │ ELK Stack VM │  │  pfSense VM  │
 │ (Attacker) │  │    (Target)   │       │  (SIEM/SOC)  │  │  (Firewall)  │
 └──────┬─────┘  └──────┬────────┘       └──────┬───────┘  └──────┬───────┘
        │               │                       │                 │
        └───────────────┴──────────────┬────────┴─────────────────┘
                                       │
                               Internal Lab Network
```

---

## Project Goals

* Build a realistic SOC (Security Operations Center) lab
* Simulate cyberattacks using offensive tools
* Detect and analyze attacks using SIEM
* Create professional security documentation
* Implement layered network defenses

---

## Technologies Used

| Category               | Tools                                       |
| ---------------------- | ------------------------------------------- |
| Virtualization         | VirtualBox                                  |
| Offensive Security     | Kali Linux                                  |
| Vulnerable Targets     | Metasploitable, DVWA                        |
| SIEM                   | ELK Stack (Elasticsearch, Logstash, Kibana) |
| Log Shippers           | Filebeat, Metricbeat                        |
| Vulnerability Scanning | Tenable (Nessus)                            |
| Networking             | pfSense                                     |
| Containerization       | Docker                                      |

---

## Core Lab Components

### 1. SOC / SIEM Lab

A centralized logging and monitoring system.

**Setup Steps:**

1. Deploy ELK stack (via Docker or VM)
2. Install Filebeat & Metricbeat on target systems
3. Configure Logstash pipelines
4. Create Kibana dashboards
5. Set up alerting rules

**Outcomes:**

* Log ingestion from multiple sources
* Real-time monitoring dashboards
* Alert generation for suspicious activity

---

### 2. Attack Simulation (Red Team)

**Using Kali Linux:**

* Network scanning (`nmap`)
* Vulnerability enumeration
* Exploitation (Metasploit)

**Workflow:**

```
Scan Network → Identify Target → Exploit Vulnerability → Gain Access
```

**Example Activities:**

* Scan for open ports/services
* Exploit known vulnerabilities in Metasploitable
* Test SIEM detection rules

---

### 3. Vulnerability Assessment

**Tools:**

* Tenable (Nessus)
* DVWA (for web vulnerabilities)

**Process:**

1. Scan target systems
2. Identify vulnerabilities
3. Rank by severity
4. Recommend fixes

**Deliverables:**

* Vulnerability Report
* Risk Analysis
* Remediation Plan

---

### 4. Incident Response

**Process:**

```
Detection → Analysis → Containment → Eradication → Recovery → Lessons Learned
```

**Outputs:**

* Incident Response Plan
* Alert Rules
* Attack Timeline Analysis

---

### 5. Network Monitoring & IDS

**Goal:**
Monitor traffic and detect anomalies or attacks.

**Implementation Ideas:**

* Analyze packet traffic
* Identify unusual patterns
* Detect brute force or scanning activity

**Future Add-ons:**

* Suricata or Snort integration

---

### 6. Firewall Configuration (pfSense)

**Setup Goals:**

* Segment lab networks
* Control traffic between attacker and target
* Block malicious activity

**Example Rules:**

* Allow internal traffic only
* Block suspicious ports
* Log denied traffic

---

## Docker Usage

Docker will be used to:

* Deploy ELK stack quickly
* Run lightweight services
* Improve scalability of the lab

---

## Example Attack-to-Detection Workflow

```
1. Kali scans network (Nmap)
2. Finds vulnerable service on Metasploitable
3. Exploit launched (Metasploit)
4. Logs generated on target
5. Filebeat sends logs to ELK
6. Kibana dashboard updates
7. Alert triggered
8. Incident response initiated
```

---

## Sample Deliverables

* ✅ Vulnerability Assessment Report
* ✅ Incident Response Plan
* ✅ SIEM Dashboard Screenshots
* ✅ Attack Simulation Documentation
* ✅ Firewall Rule Set Documentation

---

## Setup Guide (Quick Start)

### 1. Prepare Host

* Install VirtualBox
* Ensure sufficient RAM (8GB+ recommended)

### 2. Create Virtual Machines

* Kali Linux
* Metasploitable
* ELK Stack VM or Docker container
* pfSense firewall

### 3. Configure Network

* Use **Host-Only Adapter** for isolation
* Route traffic through pfSense

### 4. Install Tools

* ELK Stack
* Filebeat / Metricbeat
* Nessus
* DVWA (on target)

### 5. Test the Lab

* Run a scan from Kali
* Verify logs appear in Kibana
* Trigger alerts

---

## Future Enhancements

* Add Active Directory environment
* Simulate phishing attacks
* Automate response with scripts
* Add EDR tools

