# Assignment 01 — Cyber Foundations: OS & Networking Essentials

This assignment focuses on the fundamentals of cybersecurity, Linux command-line skills and computer networking. It includes two Cisco Networking Academy courses and practical exercises on OverTheWire Bandit.

## Table of Contents

- [Lab 1 — Introduction to Cybersecurity (Cisco)](#lab-1--introduction-to-cybersecurity-cisco)
- [Lab 2 — OverTheWire Bandit](#lab-2--overthewire-bandit)
- [Lab 3 — Networking Basics (Cisco)](#lab-3--networking-basics-cisco)
- [Overall Learning Outcomes](#overall-learning-outcomes)

---

# Lab 1 — Introduction to Cybersecurity (Cisco)

**Platform:** Cisco Networking Academy  
**Course:** Introduction to Cybersecurity

### Course Completion Badges

I completed this course twice and obtained the following badges:

- [Cisco Introduction to Cybersecurity — Badge 1](https://www.credly.com/badges/202239c1-4527-4c95-b7a2-07d1954f81d6/public_url)
- [Cisco Introduction to Cybersecurity — Badge 2](https://www.credly.com/badges/ae2f98e7-ad66-457f-9f90-73eb224e25d3/public_url)

## Modules Covered

### Module 1 — Introduction to Cybersecurity

This module introduced the fundamentals of cybersecurity and explained the importance of protecting personal and organizational data against cybercriminals.

Topics covered:
- Different types of attackers: White Hat, Gray Hat and Black Hat hackers.
- Common threats such as phishing, identity theft and state-sponsored cyberwarfare.
- The Stuxnet malware case.
- The McCumber Cube model.
- The CIA Triad: Confidentiality, Integrity and Availability.
- The three states of data: processing, storage and transmission.

### Module 2 — Attacks, Concepts and Techniques

This module explored how cyberattacks work and how attackers exploit vulnerabilities.

Topics covered:
- Malware types: spyware, ransomware, viruses, worms and Trojans.
- Social engineering and common infiltration techniques.
- DoS and DDoS attacks.
- Botnets and Man-in-the-Middle attacks.
- Hardware and software vulnerabilities.
- Exploits such as Rowhammer and SYNful Knock.
- Emerging threats such as cryptojacking.

### Module 3 — Protecting Your Data and Privacy

This module focused on protecting devices, networks and personal information.

Topics covered:
- Firewalls and antivirus software.
- Strong passwords and passphrases.
- Data encryption.
- Online privacy and safe social media practices.
- Two-Factor Authentication (2FA).
- OAuth authentication.
- Risks associated with public Wi-Fi and untrusted downloads.

### Module 4 — Protecting the Organization

This module introduced security technologies and organizational approaches used to protect enterprise environments.

Topics covered:
- Firewalls, IDS/IPS and VPNs.
- Antimalware solutions and port scanning.
- Honeypots and NetFlow.
- Penetration testing.
- Computer Security Incident Response Teams (CSIRT).
- Security playbooks.
- Security Information and Event Management (SIEM).
- Data Loss Prevention (DLP).
- Cisco Identity Services Engine (ISE) and TrustSec.

### Module 5 — Will Your Future Be in Cybersecurity?

This module explored the professional, legal and ethical aspects of working in cybersecurity.

Topics covered:
- Legal and ethical responsibilities.
- Responsible vulnerability reporting.
- Professional codes of conduct.
- Cybersecurity career opportunities.
- Certifications such as CCST, CompTIA Security+, CEH, CISSP and Cisco CyberOps Associate.
- Exploring cybersecurity careers using CyberSeek.

## Lab Summary

This course provided me with a solid understanding of cybersecurity fundamentals, including different types of attackers, malware, social engineering and DoS/DDoS attacks.

I learned about methods for protecting devices, networks and data through firewalls, encryption, strong passwords and Two-Factor Authentication. I also explored enterprise security technologies such as SIEM, DLP and Cisco ISE/TrustSec.

Finally, I gained an understanding of the legal and ethical responsibilities of cybersecurity professionals and discovered different career paths and industry certifications.

## Proof of Work

The following screenshot documents my course completion.

![Introduction to Cybersecurity — Course Completion](./Lab-01-Introduction-to-Cybersecurity/screenshots/screenshot-01.png)

---

# Lab 2 — OverTheWire Bandit

**Platform:** [OverTheWire — Bandit](https://overthewire.org/wargames/bandit/)

**Focus:** Linux Fundamentals, SSH, File Management and Command-Line Techniques.

OverTheWire Bandit is a practical wargame designed to introduce Linux command-line skills through progressively challenging levels.

During this lab, I completed Levels 0 to 10 and practiced using Linux commands to navigate directories, identify files, search for information and retrieve passwords.

## Level 0 — Connecting to the Remote Server

In this level, I learned how to connect to a remote server using SSH on a custom port (2220).

I practiced:
- Connecting to a remote machine using SSH.
- Authenticating with a username and password.
- Exploring the home directory using `ls`.
- Reading file contents using `cat readme`.

The objective was to retrieve the password required to access the next level.

**Screenshots:**

![Level 0 — Screenshot 1](./Lab-02-OverTheWire-Bandit/screenshots/level-00/screenshot-01.png)

![Level 0 — Screenshot 2](./Lab-02-OverTheWire-Bandit/screenshots/level-00/screenshot-02.png)

![Level 0 — Screenshot 3](./Lab-02-OverTheWire-Bandit/screenshots/level-00/screenshot-03.png)

## Level 0 → Level 1 — Reading a File

In this level, I practiced logging into the Bandit server as `bandit0` using SSH on port 2220.

Once connected, I used `cat readme` to display the file contents and retrieve the password for the next level. I then used it to connect as `bandit1`.

**Screenshot:**

![Level 0 to 1](./Lab-02-OverTheWire-Bandit/screenshots/level-00-to-01/screenshot-01.png)

## Level 1 → Level 2 — Handling Special Filenames

In this level, I learned that filenames beginning with a dash (`-`) can be interpreted by the shell as command options.

To read the file correctly, I used:

```bash
cat ./-
```

This explicitly identifies the file in the current directory.

This exercise helped me understand how the shell interprets command arguments and how to handle filenames containing special characters.

**Screenshot:**

![Level 1 to 2](./Lab-02-OverTheWire-Bandit/screenshots/level-01-to-02/screenshot-01.png)

## Level 2 → Level 3 — Filenames Containing Spaces

This level introduced filenames containing spaces.

I learned how to:
- Escape spaces using a backslash (`\`).
- Handle filenames containing special characters.
- Use the `--` option to indicate the end of command options and treat subsequent arguments as filenames.

This exercise helped me understand how to work with unusual filenames in Linux.

**Screenshots:**

![Level 2 to 3 — Screenshot 1](./Lab-02-OverTheWire-Bandit/screenshots/level-02-to-03/screenshot-01.png)

![Level 2 to 3 — Screenshot 2](./Lab-02-OverTheWire-Bandit/screenshots/level-02-to-03/screenshot-02.png)

## Level 3 → Level 4 — Finding Hidden Files

In this level, I learned how to identify hidden files in Linux. Hidden files usually have names beginning with a dot (`.`).

I used:

```bash
ls -la
```

This command displays all files, including hidden ones.

I discovered the hidden file `...Hiding-From-You` and learned how to access files whose names begin with special characters.

**Screenshot:**

![Level 3 to 4](./Lab-02-OverTheWire-Bandit/screenshots/level-03-to-04/screenshot-01.png)

## Level 4 → Level 5 — Identifying File Types

In this level, I used the `file` command to identify the type of each file inside the `inhere` directory.

Since the filenames did not reveal their contents, I examined the files individually.

Among the ten files, `-file07` was identified as ASCII text, meaning its contents were human-readable.

**Screenshot:**

![Level 4 to 5](./Lab-02-OverTheWire-Bandit/screenshots/level-04-to-05/screenshot-01.png)

## Level 5 → Level 6 — Searching with File Properties

In this level, I learned how to use the `find` command with multiple filters to locate a specific file based on its properties.

The search criteria included:
- Exact size: 1033 bytes.
- File type: regular file.
- Permissions: not executable.

I used options such as `-size 1033c` and `! -executable` to narrow down the search results.

**Screenshot:**

![Level 5 to 6](./Lab-02-OverTheWire-Bandit/screenshots/level-05-to-06/screenshot-01.png)

## Level 6 → Level 7 — Searching Across the Filesystem

In this level, I learned how to search across the entire filesystem using `find`.

I used ownership and file-size filters such as:
- `-user`
- `-group`
- `-size`

I also discovered the usefulness of redirecting error messages to `/dev/null` using:

```bash
2>/dev/null
```

This prevents permission-related error messages from cluttering the search results.

**Screenshot:**

![Level 6 to 7](./Lab-02-OverTheWire-Bandit/screenshots/level-06-to-07/screenshot-01.png)

## Level 7 → Level 8 — Searching Text with Grep

In this level, I learned how to search for a specific word inside a file using `grep`.

Since `data.txt` contained many lines, I used:

```bash
grep millionth data.txt
```

This allowed me to locate the line containing the required password without manually reading the entire file.

**Screenshot:**

![Level 7 to 8](./Lab-02-OverTheWire-Bandit/screenshots/level-07-to-08/screenshot-01.png)

## Level 8 → Level 9 — Finding Unique Lines

In this level, I learned how to combine `sort` and `uniq` using a pipe (`|`) to identify the only line that appears once in a file.

The commands used were:

```bash
sort data.txt | uniq -u
```

I also learned that `uniq` works on consecutive duplicate lines, which is why sorting the input first is important.

**Screenshot:**

![Level 8 to 9](./Lab-02-OverTheWire-Bandit/screenshots/level-08-to-09/screenshot-01.png)

## Level 9 → Level 10 — Extracting Readable Strings

In this level, I learned how to extract human-readable text from a binary file using the `strings` command.

Since `data.txt` contained binary data, I combined `strings` with `grep`:

```bash
strings data.txt | grep "==="
```

This helped me identify the line containing the password, which was preceded by several equal signs.

**Screenshot:**

![Level 9 to 10](./Lab-02-OverTheWire-Bandit/screenshots/level-09-to-10/screenshot-01.png)

## Lab Summary

Through these Bandit levels, I gained practical experience with Linux command-line operations and remote server access.

I practiced SSH authentication, file navigation, handling unusual filenames, identifying hidden files, searching the filesystem and extracting information from text and binary files.

I also improved my understanding of Linux commands such as `ls`, `cat`, `find`, `file`, `grep`, `sort`, `uniq` and `strings`, as well as pipes and output redirection.

---

# Lab 3 — Networking Basics (Cisco)

**Platform:** Cisco Networking Academy  
**Course:** Networking Basics

### Course Completion Badge

[View Cisco Networking Basics Badge](https://www.credly.com/badges/b13494b6-198f-48d3-a70d-ec44c42c03ba/public_url)

## Modules Covered

### Module 1 — Communication in a Connected World

This module introduced the fundamentals of networking and explained that the Internet is a global network of interconnected networks with no single owner.

Topics covered:
- How data is transmitted using bits and signals.
- Electrical, optical and wireless signals.
- Bandwidth versus throughput.
- The impact of latency on network performance.

### Module 2 — Network Components, Types and Connections

This module explained the roles of clients and servers, including peer-to-peer networks.

Topics covered:
- End devices.
- Intermediate network devices.
- Network media.
- Internet Service Providers (ISPs).
- Internet connection technologies such as cable, DSL, cellular and satellite.

### Module 3 — Wireless and Mobile Networks

This module covered wireless and mobile connectivity technologies.

Topics covered:
- Cellular networks (4G and 5G).
- Wi-Fi and Bluetooth.
- GPS and NFC.
- Wireless connectivity on Android and iOS.
- Basic wireless security and device configuration.

### Module 4 — Build a Home Network

This module focused on the components and configuration of a typical home network.

Topics covered:
- Home router components and Ethernet ports.
- Internet and wireless interfaces.
- Wired technologies: Ethernet, coaxial and fiber.
- Wireless technologies: Wi-Fi and Bluetooth.
- SSID configuration.
- Wireless network modes and basic security settings.

### Module 5 — Communication Principles

This module explained how communication protocols define the rules used by devices to exchange information.

Topics covered:
- Network communication protocols.
- Message formatting, size and timing.
- Encapsulation.
- OSI reference model.
- TCP/IP reference model.
- Mapping protocols such as TCP, IP and HTTP to network layers.

### Module 6 — Network Media

This module introduced the three main types of network transmission media.

Topics covered:
- Copper cables and electrical signals.
- Fiber-optic cables and light signals.
- Wireless transmission using electromagnetic waves.
- Factors influencing media selection:
  - Maximum distance.
  - Operating environment.
  - Data quantity and speed.
  - Cost.

### Module 7 — The Access Layer

This module explained how data is encapsulated into frames and transmitted across Ethernet networks.

Topics covered:
- Encapsulation and Ethernet frames.
- Source and destination MAC addresses.
- Ethernet switches.
- MAC address tables.
- How switches learn MAC addresses and make forwarding decisions.

### Module 8 — The Internet Protocol

This module introduced IPv4 addressing and its structure.

Topics covered:
- IPv4 addresses as 32-bit logical addresses.
- Network and host portions.
- Subnet masks.
- Identifying network addresses.
- Determining whether devices belong to the same network.

### Module 9 — IPv4 and Network Segmentation

This module explored IPv4 address types and the importance of network segmentation.

Topics covered:
- Unicast, broadcast and multicast addresses.
- Public and private IPv4 addresses.
- Special-use addresses, including loopback and APIPA.
- Network segmentation.
- Broadcast domains.
- Subnetting and network performance.

### Module 10 — IPv6 Addressing Formats and Rules

This module explained why IPv6 was introduced and how its addressing system works.

Topics covered:
- IPv4 address exhaustion.
- 128-bit IPv6 addresses.
- Hexadecimal notation and hextets.
- Removing leading zeros.
- Compressing consecutive zero hextets using `::`.

### Module 11 — Dynamic Addressing with DHCP

This module introduced the differences between static and dynamic IP addressing.

Topics covered:
- Static IPv4 configuration.
- Dynamic Host Configuration Protocol (DHCP).
- Automatic IP address assignment.
- DHCP address leases.
- DHCP deployment in home and enterprise networks.

### Module 12 — Gateways to Other Networks

This module explained how routers allow devices to communicate with networks outside their local network.

Topics covered:
- Default gateways.
- Router interfaces.
- Forwarding traffic to other networks.
- Network Address Translation (NAT).
- Translating private IPv4 addresses into public addresses.

### Module 13 — The ARP Process

This module explained how IPv4 and MAC addresses work together during network communication.

Topics covered:
- MAC addresses and IPv4 addresses.
- Local and remote network communication.
- Default gateway MAC addresses.
- Address Resolution Protocol (ARP).
- ARP broadcast requests and unicast replies.
- Broadcast domains and routers.

### Module 14 — Routing Between Networks

This module introduced routing and explained how routers determine where packets should be forwarded.

Topics covered:
- Layer 3 IP addressing.
- Routing tables.
- Selecting paths for packets.
- Default gateways.
- Communication between different networks.
- LAN segmentation.

### Module 15 — TCP and UDP

This module explored the two main transport-layer protocols.

Topics covered:
- TCP as a connection-oriented and reliable protocol.
- Acknowledgments and retransmissions.
- UDP as a connectionless protocol.
- Real-time applications.
- Port numbers and socket pairs.
- Using `netstat` to view active network connections.

### Module 16 — Application Layer Services

This module covered the application services used in everyday network communication.

Topics covered:
- HTTP and HTTPS for web browsing.
- FTP for file transfers.
- SMTP, POP3 and IMAP for email.
- DNS for domain name resolution.
- Telnet and SSH for remote access.
- Text messaging and VoIP services.

### Module 17 — Network Testing Utilities

This module introduced common command-line tools used to troubleshoot network connectivity.

Commands covered:

| Command    | Purpose                            |
|------------|------------------------------------|
| `ipconfig` | Display IP configuration           |
| `ping`     | Test network connectivity          |
| `netstat`  | Display active network connections |
| `tracert`  | Trace the route to a destination   |
| `nslookup` | Query DNS servers                  |

I also learned how to interpret ping results and distinguish between local network problems, DNS failures and remote connectivity issues.

## Lab Summary

This course provided me with a solid foundation in computer networking, covering how data is transmitted, encapsulated into frames and packets, and routed across networks using IPv4 and IPv6.

I studied the OSI and TCP/IP models, DHCP, NAT, ARP, routing, TCP/UDP and application-layer services such as HTTP, FTP, DNS and SMTP.

I also developed practical knowledge of network troubleshooting commands, including `ipconfig`, `ping`, `netstat`, `tracert` and `nslookup`.

These concepts provide an important foundation for further studies in cybersecurity, network administration and penetration testing.

## Proof of Work

The following screenshot documents my Cisco Networking Basics course completion.

![Networking Basics — Course Completion](./Lab-03-Networking-Basics/screenshots/screenshot-01.png)

---

# Overall Learning Outcomes

After completing this assignment, I strengthened my knowledge in three important areas:

**Cybersecurity Fundamentals**
- Understanding common cyber threats, attacks and vulnerabilities.
- Learning basic security principles and organizational protection methods.
- Understanding legal and ethical responsibilities in cybersecurity.

**Linux Command-Line Skills**
- Connecting to remote systems using SSH.
- Navigating Linux directories and managing files.
- Searching for files and extracting information.
- Using command-line utilities, pipes and redirection.

**Computer Networking**
- Understanding network components and communication models.
- Working with IPv4, IPv6, subnetting and network segmentation.
- Understanding routing, DHCP, NAT, ARP, TCP and UDP.
- Using basic network troubleshooting commands.

This assignment established a foundation for the more advanced cybersecurity topics covered in the following assignments.

---

**Assignment Status:** Completed