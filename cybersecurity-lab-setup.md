# Cybersecurity Home Lab Setup Guide

## Overview
This guide will help you build a comprehensive home security lab following Daniel Miessler's recommendations and industry best practices. The lab is designed for hands-on learning through the Socratic method and trial-and-error experimentation.

## Hardware Requirements

### Minimum Setup (Budget-Friendly)
- **Primary Machine**: Laptop/Desktop with 16GB RAM, 500GB SSD
- **CPU**: Intel i5/AMD Ryzen 5 or better
- **Network**: Router with VLAN capabilities (or separate lab router)
- **Storage**: External drive for VM snapshots and backups

### Recommended Setup (Professional Grade)
- **Primary Machine**: Desktop with 32GB+ RAM, 1TB+ NVMe SSD
- **CPU**: Intel i7/AMD Ryzen 7 or better with virtualization support
- **Dedicated Lab Server**: Used enterprise server (Dell PowerEdge, HP ProLiant)
- **Network Equipment**: Managed switch, enterprise firewall (Sophos, pfSense)
- **Storage**: NAS for centralized storage and backups

### Cloud Lab Options
- **AWS/Azure/GCP**: VPS instances for specific projects
- **TryHackMe**: Pre-built vulnerable machines
- **HackTheBox**: Advanced penetration testing labs
- **VulnHub**: Downloadable vulnerable VMs

## Software Stack

### Virtualization Platform
- **VMware Workstation Pro** (Recommended for Windows)
- **VMware Fusion** (Mac)
- **VirtualBox** (Free alternative)
- **Proxmox** (For dedicated lab server)

### Essential Operating Systems
1. **Kali Linux** - Penetration testing and security tools
2. **Ubuntu Server** - Linux administration and services
3. **Windows Server** - Active Directory and Windows security
4. **pfSense/OPNsense** - Firewall and network security
5. **Metasploitable** - Vulnerable Linux for practice
6. **Windows 10/11** - Client-side security testing

### Core Services to Deploy
- Active Directory Domain Controller
- DNS Server (BIND9 or Windows DNS)
- DHCP Server
- Web Server (Apache/Nginx + PHP)
- Database Server (MySQL/PostgreSQL)
- Email Server (Postfix/Dovecot)
- VPN Server (OpenVPN/WireGuard)
- SIEM/Log Management (ELK Stack)

## Network Architecture

### Lab Network Design
```
Internet
    |
[Firewall/Router] (192.168.1.1)
    |
[Managed Switch]
    |
+-- [DMZ] (192.168.1.0/24)
|   +-- Web Server
|   +-- Email Server
|   +-- VPN Server
|
+-- [Internal] (192.168.10.0/24)
|   +-- Domain Controller
|   +-- Workstations
|   +-- Internal Services
|
+-- [Management] (192.168.100.0/24)
    +-- Kali Linux
    +-- Monitoring Tools
    +-- Backup Systems
```

### VLAN Configuration
- **VLAN 10**: DMZ (Public-facing services)
- **VLAN 20**: Internal (Corporate network)
- **VLAN 30**: Management (Security tools)
- **VLAN 40**: Guest (Isolated network)

## Initial Setup Checklist

### Phase 1: Foundation (Weeks 1-2)
- [ ] Install virtualization software
- [ ] Set up basic network topology
- [ ] Deploy pfSense firewall
- [ ] Configure VLANs and routing
- [ ] Install Kali Linux
- [ ] Set up Windows Server for AD

### Phase 2: Core Services (Weeks 3-4)
- [ ] Deploy Active Directory Domain Controller
- [ ] Configure DNS and DHCP
- [ ] Set up web server with vulnerable applications
- [ ] Deploy email server
- [ ] Install monitoring tools (Wireshark, tcpdump)

### Phase 3: Security Tools (Weeks 5-6)
- [ ] Install SIEM (ELK Stack or Splunk)
- [ ] Deploy vulnerability scanner (OpenVAS/Nessus)
- [ ] Set up intrusion detection (Snort/Suricata)
- [ ] Configure log aggregation
- [ ] Install backup solutions

### Phase 4: Advanced Scenarios (Weeks 7-8)
- [ ] Deploy vulnerable applications (DVWA, WebGoat)
- [ ] Set up honeypots
- [ ] Configure advanced firewall rules
- [ ] Implement network segmentation
- [ ] Create incident response procedures

## Learning Methodology

### Socratic Questioning Framework
For each lab exercise, ask yourself:
1. **What** am I trying to accomplish?
2. **Why** is this important for security?
3. **How** does this relate to real-world scenarios?
4. **What if** this configuration was different?
5. **What are** the potential security implications?
6. **How would** an attacker exploit this?

### Trial and Error Process
1. **Research** the topic thoroughly
2. **Plan** your approach and expected outcomes
3. **Implement** the solution
4. **Test** and validate functionality
5. **Break** things intentionally to understand failure modes
6. **Document** lessons learned and best practices
7. **Iterate** and improve your approach

## Next Steps
1. Review the learning curriculum in `cybersecurity-learning-curriculum.md`
2. Set up your lab environment following this guide
3. Begin with foundational exercises
4. Progress through intermediate and advanced scenarios
5. Document your journey and build your portfolio

## Resources
- [Daniel Miessler's Career Guide](https://danielmiessler.com/blog/build-successful-infosec-career)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [SANS Reading Room](https://www.sans.org/reading-room/)
- [Cybrary](https://www.cybrary.it/)
- [Professor Messer](https://www.professormesser.com/)

---
*Remember: The lab is where you learn, experiment, and grow. Don't be afraid to break things - that's how you understand how they work!*
