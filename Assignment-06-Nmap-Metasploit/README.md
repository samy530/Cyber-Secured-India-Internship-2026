# Assignment 06 — Nmap & Metasploit

This assignment focuses on network scanning, host discovery, service enumeration and vulnerability assessment using Nmap and the Metasploit Framework.

Through practical labs, I explored different network discovery techniques, port scanning methods, firewall evasion options and the fundamentals of Metasploit modules and payloads.

## Table of Contents

- [1. Nmap](#1-nmap)
  - [Lab 1 — Nmap Live Host Discovery](#lab-1--nmap-live-host-discovery)
  - [Lab 2 — Nmap](#lab-2--nmap)
- [2. Metasploit](#2-metasploit)
  - [Lab 1 — Metasploit: Introduction](#lab-1--metasploit-introduction)
- [Overall Learning Outcomes](#overall-learning-outcomes)

---

# 1. Nmap

**Focus:** Network Discovery, Port Scanning and Service Enumeration

Nmap (Network Mapper) is a network scanning tool used to discover hosts, identify open ports, detect services and gather information about network environments.

## Lab 1 — Nmap Live Host Discovery

**Platform:** TryHackMe  
**Focus:** Host Discovery and Network Enumeration

This lab introduced different techniques used by Nmap to identify active hosts on a network before performing more detailed scans.

### Techniques Explored

- **ARP Discovery:** Detecting active devices on the local subnet.
- **ICMP Probes:** Using echo, timestamp and address-mask requests.
- **TCP Discovery:** Using SYN and ACK probes to identify reachable hosts.
- **UDP Discovery:** Using UDP probes when ICMP-based discovery is restricted.
- **Target Specification:** Scanning individual IP addresses, CIDR ranges and target lists.
- **Reverse DNS Lookup:** Resolving IP addresses into domain names.

### Lab Summary

In this lab, I learned how Nmap discovers live hosts using different network protocols and probing techniques.

I explored ARP discovery on local networks, ICMP-based probing and TCP or UDP discovery when ICMP traffic is blocked.

I also practiced specifying targets using IP addresses, ranges and CIDR notation, as well as performing reverse DNS lookups.

This exercise helped me understand how host discovery provides an initial overview of a network before conducting port scanning and service enumeration.

**Screenshot:**

![Nmap Live Host Discovery](./nmap/lab-01.png)

---

## Lab 2 — Nmap

**Platform:** TryHackMe  
**Focus:** Port Scanning, Service Detection and Firewall Evasion

This lab explored Nmap's scanning capabilities and different techniques used to identify open ports, running services and potential vulnerabilities.

### Techniques Explored

**Port Scanning Methods**

- **TCP Connect Scan (`-sT`):** Establishing full TCP connections to identify open ports.
- **SYN Scan (`-sS`):** Performing half-open TCP scanning.
- **UDP Scan (`-sU`):** Identifying UDP services.
- **NULL Scan (`-sN`):** Sending TCP packets without flags.
- **FIN Scan (`-sF`):** Using FIN packets during scanning.
- **Xmas Scan (`-sX`):** Sending TCP packets with specific flags enabled.

**Firewall Evasion Techniques**

- Fragmenting packets using `-f`.
- Controlling packet fragmentation with `--mtu`.
- Modifying packet size using `--data-length`.
- Skipping host discovery using `-Pn`.

**Nmap Scripting Engine (NSE)**

- Automating enumeration tasks using `--script`.
- Identifying potentially exposed services.
- Checking for anonymous FTP access.
- Using scripts to gather additional information about target services.

### Lab Summary

During this lab, I gained practical experience with different Nmap scanning techniques and learned how to adapt scans depending on the target network and its security controls.

I explored TCP and UDP scanning, firewall evasion options and the Nmap Scripting Engine to automate enumeration tasks.

I also practiced identifying open ports, detecting services and gathering information that could help identify potential vulnerabilities.

This exercise improved my understanding of network reconnaissance and vulnerability assessment using Nmap.

**Screenshot:**

![Nmap — Port Scanning](./nmap/lab-02.png)

---

# 2. Metasploit

**Focus:** Exploitation Framework, Modules and Payloads

The Metasploit Framework is a penetration testing platform used to develop, configure and execute exploits, as well as perform security testing and post-exploitation activities.

## Lab 1 — Metasploit: Introduction

**Platform:** TryHackMe  
**Focus:** Metasploit Framework Fundamentals

This lab introduced the architecture and main components of the Metasploit Framework, including its modules, exploits and payloads.

### Topics Covered

**Metasploit Module Categories**

- **Auxiliary:** Modules used for scanning, enumeration and other security testing tasks.
- **Encoders:** Modules used to encode payloads.
- **Evasion:** Modules designed to test or bypass certain security detection mechanisms.
- **Exploits:** Modules that leverage vulnerabilities in target systems.
- **NOPs:** Modules providing No Operation instructions.
- **Payloads:** Code executed on a target after successful exploitation.
- **Post:** Modules used for post-exploitation activities.

**Payload Types**

- **Single (Inline) Payloads:** Self-contained payloads that perform their functionality independently.
- **Staged Payloads:** Payloads delivered in multiple stages, where an initial component establishes the execution process and retrieves the remaining payload.

**Working with MSFconsole**

I also practiced using the Metasploit command-line interface:

- Launching and navigating `msfconsole`.
- Searching for available modules.
- Selecting exploits and other modules.
- Configuring module options.
- Understanding how exploits and payloads are selected and configured.

### Lab Summary

This lab helped me understand the core architecture of the Metasploit Framework and the purpose of its different module categories.

I learned the differences between exploits, payloads and auxiliary modules, as well as the distinction between single and staged payloads.

I also gained practical experience navigating `msfconsole`, searching for modules and configuring them for controlled penetration testing exercises.

**Screenshot:**

![Metasploit — Introduction](./metasploit/lab-01.png)

---

# Overall Learning Outcomes

After completing this assignment, I strengthened my knowledge in three important areas:

**Network Discovery**
- Discovering active hosts using ARP, ICMP, TCP and UDP.
- Working with IP addresses, ranges and CIDR notation.
- Performing reverse DNS lookups.

**Network Scanning and Enumeration**
- Understanding TCP Connect, SYN and UDP scans.
- Exploring NULL, FIN and Xmas scanning techniques.
- Using firewall evasion options.
- Automating enumeration with the Nmap Scripting Engine.
- Identifying open ports and running services.

**Metasploit Framework**
- Understanding the architecture and module categories.
- Distinguishing exploits, payloads and auxiliary modules.
- Understanding single and staged payloads.
- Using MSFconsole to search for and configure modules.

This assignment provided practical experience with network reconnaissance and the fundamentals of exploitation frameworks, establishing a foundation for more advanced penetration testing activities.

---

**Assignment Status:** Completed