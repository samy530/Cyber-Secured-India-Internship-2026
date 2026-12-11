# Assignment 03 — Reconnaissance

This assignment focuses on reconnaissance techniques used during the early stages of a cybersecurity assessment. It covers passive reconnaissance, active reconnaissance and Open-Source Intelligence (OSINT) through three practical labs on TryHackMe.

The exercises helped me understand how information about a target can be collected, analyzed and used to identify potential security risks.

## Table of Contents

- [Lab 1 — Passive Reconnaissance (TryHackMe)](#lab-1--passive-reconnaissance-tryhackme)
- [Lab 2 — Active Reconnaissance (TryHackMe)](#lab-2--active-reconnaissance-tryhackme)
- [Lab 3 — OhSINT (TryHackMe)](#lab-3--ohsint-tryhackme)
- [Overall Learning Outcomes](#overall-learning-outcomes)

---

# Lab 1 — Passive Reconnaissance (TryHackMe)

**Platform:** [TryHackMe — Passive Reconnaissance](https://tryhackme.com/room/passiverecon)  
**Focus:** OSINT, Domain Information and DNS Enumeration

This lab introduced the fundamentals of passive reconnaissance: gathering information about a target without directly interacting with its infrastructure.

## Topics Covered

During this lab, I practiced using several tools and techniques:

- **WHOIS:** Extracting domain registration details and ownership information.
- **dig and nslookup:** Querying DNS records and retrieving domain information.
- **DNSDumpster:** Discovering subdomains and mapping DNS infrastructure.
- **crt.sh:** Identifying subdomains through Certificate Transparency logs.
- **Shodan:** Discovering exposed services and internet-connected devices.

## Lab Summary

This exercise helped me understand how publicly available information can reveal important details about a target without directly contacting its systems.

I learned how to investigate domain registrations, query DNS records, discover subdomains and identify potentially exposed services.

Passive reconnaissance is an important first step in security assessments because it helps build an initial picture of the target while minimizing direct interaction.

**Achievement:** [View completed TryHackMe room](https://tryhackme.com/room/passiverecon)

**Screenshot:**

![Passive Reconnaissance — Completion](./Lab-01-Passive-Reconnaissance/screenshots/screenshot-01.png)

---

# Lab 2 — Active Reconnaissance (TryHackMe)

**Platform:** [TryHackMe — Active Reconnaissance](https://tryhackme.com/room/activerecon)  
**Focus:** Network Enumeration, Service Discovery and Banner Grabbing

This lab introduced active reconnaissance, which involves directly interacting with a target system to collect information.

Unlike passive reconnaissance, these activities can generate network traffic and leave traces in system logs, IDS alerts and WAF events.

## Topics Covered

During this lab, I practiced:

- **Browser Developer Tools:** Inspecting HTTP headers, JavaScript sources and digital certificates.
- **Ping:** Testing host reachability and examining TTL values to make basic operating system inferences.
- **Traceroute:** Mapping network paths and identifying intermediate routers.
- **Telnet:** Connecting to network services and inspecting their responses.
- **Netcat:** Performing banner grabbing on services such as HTTP (port 80) and FTP (port 21).

## Lab Summary

This exercise helped me understand how direct interaction with a target can reveal information about its network configuration, operating system and running services.

I practiced using common network utilities to test connectivity, trace network routes and identify service information through banner grabbing.

I also learned that active reconnaissance is more detectable than passive reconnaissance because it generates traffic that may be recorded or monitored by security systems.

**Achievement:** [View completed TryHackMe room](https://tryhackme.com/room/activerecon)

**Screenshot:**

![Active Reconnaissance — Completion](./Lab-02-Active-Reconnaissance/screenshots/screenshot-01.png)

---

# Lab 3 — OhSINT (TryHackMe)

**Platform:** [TryHackMe — OhSINT](https://tryhackme.com/room/ohsint)  
**Focus:** Open-Source Intelligence (OSINT) and Digital Footprinting

This lab demonstrated how publicly available information can be used to investigate a target's digital footprint.

Starting from a single image, I explored how metadata and information found across different online platforms can be connected to uncover additional details.

## Topics Covered

During this investigation, I explored:

- **Image Metadata:** Examining image properties and identifying potentially useful information.
- **GitHub:** Investigating publicly available profiles and digital traces.
- **Twitter:** Searching for information connected to the target.
- **WordPress:** Exploring publicly available online content.
- **Wigle.net:** Investigating wireless network information, including Wi-Fi SSIDs.
- **Information Correlation:** Connecting findings from different sources to build a broader picture of the target.

## Lab Summary

This challenge demonstrated how a single image's metadata can become the starting point of a broader OSINT investigation.

By following information across different online platforms, I was able to uncover details related to the target's identity, city, Wi-Fi SSID, email address, holiday location and password.

The exercise highlighted the importance of operational security (OPSEC) and the risks associated with reusing passwords, exposing wireless network information and sharing geotagged photographs.

**Achievement:** [View completed TryHackMe room](https://tryhackme.com/room/ohsint)

**Screenshot:**

![OhSINT — Completion](./Lab-03-OhSINT/screenshots/screenshot-01.png)

---

# Overall Learning Outcomes

After completing this assignment, I strengthened my knowledge in three important areas:

**Passive Reconnaissance**
- Gathering information without directly interacting with target infrastructure.
- Investigating domain registration and DNS records.
- Discovering subdomains and exposed services using public sources.

**Active Reconnaissance**
- Interacting directly with target systems to collect technical information.
- Testing connectivity and tracing network routes.
- Identifying services through banner grabbing.
- Understanding the traces generated by active scanning and enumeration.

**OSINT and Digital Footprinting**
- Collecting and correlating publicly available information.
- Analyzing image metadata and online profiles.
- Understanding how small information leaks can expose sensitive details.
- Recognizing the importance of strong OPSEC practices.

This assignment provided practical experience with reconnaissance tools and techniques commonly used during the information-gathering phase of penetration testing.

---

**Assignment Status:** Completed