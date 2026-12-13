# 🛡️ SSK Software - Secure Three-Site Network Design

## 📘 Designing, Writing the Policy for, and Defending a Company Network

I built this project for my Computer and Network Security class (CSET 4850, University of Toledo) to practice designing a network from the security side first: what needs to be protected, who is allowed to reach it, and which tools enforce that. The company is SSK Software Inc., with three offices (Toledo, Napoleon, and Port Clinton) and about 100 devices at each one. Toledo is the hub and the only link to the Internet, and it hosts the public Web, Email, and File servers.

The project has two parts. The **final project** is a written Security Policy, a written Security Mechanism document, a short Summary Report with a Cisco Packet Tracer layout, and a recorded walkthrough video. The **DMZ lab** is a working Packet Tracer build, with a Cisco ASA firewall that keeps the public servers in a DMZ, plus a report that explains how it works and tests it.

---

## ✅ Verification

| Check | Result |
|---|---|
| Three-site Packet Tracer layout (routers, switches, access points, PCs, WAN) | Built, all links green (`screenshots/network-layout-three-sites.png`) |
| Internet to the DMZ Web Server on `203.0.113.3` (HTTP through NAT) | **Pass** |
| Internet to the private inside network (`10.1.10.20`) | **Blocked**, as designed |
| Internet to the Web Server by ping | **Blocked**, only the web ports are open |
| Inside user to the DMZ Web Server (`172.16.10.10`) | **Pass** |
| Security Policy, Security Mechanism, Summary Report | Written and submitted |
| Walkthrough video, 6:36 with captions | Recorded and submitted |

The firewall tests are listed with screenshots in `dmz-lab/docs/test-matrix.md`. The Security Policy and Mechanism are written documents. I did not simulate every control in them (for example IPsec, 802.1X, or the IDS) in Packet Tracer.

---

## 🧠 Skills I Developed

### **Security Policy Writing**
- Choosing the right policy type for a company: commercial, with integrity first and confidentiality second, using role-based access control, mandatory classification for sensitive data, and discretionary sharing on local file shares
- Sorting data into five classes (Public, Internal, Sensitive, Confidential, Restricted) and four user classes
- Planning for the threat classes of disclosure, deception, disruption, and usurpation, and tying each threat to a protection
- Writing down what the company trusts and why: by role, by zone, and by verified third parties

### **Security Mechanisms**
- Matching cryptography to the job: AES for data, RSA or ECDSA for keys and certificates, SHA-256 for integrity, TLS and IPsec for traffic in transit
- Laying out the full key lifecycle from generation to destruction
- Applying the secure design principles (least privilege, fail-safe defaults, defense in depth) to a real network design
- Choosing authentication methods, confinement, malicious logic defenses, central logging, intrusion detection, firewalls, proxies, and a DMZ

### **Firewall and DMZ Configuration (Cisco ASA)**
- Building three security zones (outside, inside, DMZ) with different trust levels
- Writing a default-deny firewall with one access list per direction
- Publishing three DMZ servers through static NAT, with only the ports each one needs
- Troubleshooting a return-traffic problem and fixing it with a stricter, safer rule

### **Network Documentation**
- Planning IP addresses for three sites, a WAN, a DMZ, and an Internet side
- Writing a plain-language summary report and recording a walkthrough video

---

## ⚡ What I Built

- A three-site Cisco Packet Tracer layout: a router, a switch, an access point, and two PCs at each site, joined by a private WAN, with Toledo as the hub
- A Toledo firewall (Cisco ASA 5506-X) with outside, inside, and DMZ zones, static NAT, and three access lists
- A DMZ holding a Web Server, an Email Server, and a File Server, each reachable from the Internet only on its own ports
- A Security Policy, a Security Mechanism document, and a Summary Report
- A DMZ report that explains how the DMZ works and what protections it gives, with test screenshots
- A recorded walkthrough video with captions

### Addressing at a glance

| Network | Address |
|---|---|
| Toledo staff (VLAN 10) | 10.1.10.0/24 |
| Toledo Wi-Fi (VLAN 20) | 10.1.20.0/24 |
| Napoleon LAN | 10.2.10.0/24 |
| Port Clinton LAN | 10.3.10.0/24 |
| Private WAN | 192.168.100.0/24 |
| Toledo DMZ | 172.16.10.0/24 |
| Firewall to Toledo router | 172.16.0.0/30 |
| Internet side | 203.0.113.0/29 |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Simulation | Cisco Packet Tracer 9.0.1 |
| Devices | Cisco 2911 routers, 2960 switches, ASA 5506-X firewall, access points |
| Security | Default-deny ACLs, static NAT, security zones, DMZ |
| Concepts | RBAC, DAC, MAC, Clark-Wilson, CIA, cryptography, IDS, proxies |
| Documents | Word and PDF reports, recorded video |

---

## 🚀 Explore It

```
ssk-network-security-project/
  final-project/     Security Policy, Security Mechanism, Summary Report, video script, video
  dmz-lab/           DMZ report, device configs, IP plan, test results
    configs/         ISP router, Toledo router, Toledo firewall, Napoleon and Port Clinton routers
    docs/            ip-plan.md, test-matrix.md
  screenshots/       layout, web tests, ping tests, firewall configuration
```

To rebuild the DMZ lab in Cisco Packet Tracer, add the devices listed in `dmz-lab/docs/ip-plan.md`, set the addresses, and paste each file from `dmz-lab/configs/` into the matching device's CLI. The Packet Tracer project files (`.pkt`) are not stored in this repository.

---

## 🚀 The Learning Outcome

The biggest lesson was that a security design is a set of choices about what to *block*, and that you have to test the blocking. The DMZ was the clearest example. The web page loaded from the Internet on the first try, but the real checks were the things that should fail: pinging the inside network, and the web servers starting their own connections. When the inside users could not reach the DMZ Web Server, my first fix was wrong. Finding the real cause and fixing it with a stricter rule, instead of a wider one, taught me more than the configuration itself.

---

*Author: Aryan Rajguru*
