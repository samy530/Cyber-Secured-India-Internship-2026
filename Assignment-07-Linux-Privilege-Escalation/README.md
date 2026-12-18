# Assignment 07 — Linux Privilege Escalation

This assignment focuses on Linux privilege escalation techniques, system misconfigurations, credential discovery, and essential Linux command-line skills through hands-on practical labs.

## Table of Contents

- [1. Basic Pentesting](#1-basic-pentesting)
- [2. Linux PrivEsc](#2-linux-privesc)
- [3. Linux Strength Training](#3-linux-strength-training)
- [Overall Learning Outcomes](#overall-learning-outcomes)

---

## 1. Basic Pentesting

**Platform:** TryHackMe  
**Focus:** Linux penetration testing, service enumeration, password cracking, and privilege escalation.

### Lab Overview

Performed a penetration test against a vulnerable Linux machine, progressing from initial reconnaissance to obtaining access to another user's account.

### Techniques Practiced

- **Service Enumeration:** Used Nmap to identify open ports and running services.
- **Directory Discovery:** Performed directory brute-forcing and discovered a hidden `/development` directory.
- **SMB Enumeration:** Identified the users `jan` and `kay`.
- **Password Attacks:** Used Hydra to brute-force Jan's SSH password.
- **SSH Key Cracking:** Retrieved Kay's SSH private key and cracked its passphrase using John the Ripper.
- **Credential Discovery:** Retrieved the final password, `beeswax`.

### Key Takeaways

- Identified how weak passwords can expose SSH services to brute-force attacks.
- Understood the risks of improperly secured SSH private keys.
- Observed how information disclosure and weak file permissions can contribute to account compromise.

### Screenshot

![Basic Pentesting](./lab-01-basic-pentesting/screenshot-01.png)

---

## 2. Linux PrivEsc

**Platform:** TryHackMe  
**Focus:** Linux privilege escalation and system misconfigurations.

### Lab Overview

Practiced multiple Linux privilege escalation techniques on an intentionally misconfigured Debian virtual machine.

### Techniques Practiced

- **File Permission Exploitation:** Abused weak permissions on `/etc/shadow` and `/etc/passwd`.
- **Sudo Exploitation:** Used sudo shell escapes and environment variable manipulation.
- **Cron Job Exploitation:** Exploited scheduled tasks through PATH manipulation and wildcard abuse.
- **SUID/SGID Exploitation:** Practiced shared object injection and shell-based exploitation techniques.
- **Credential Discovery:** Retrieved credentials from shell history files, configuration files, and SSH keys.
- **NFS Exploitation:** Abused insecure NFS configurations and root squashing.
- **Kernel Exploitation:** Explored kernel vulnerabilities to obtain root privileges.

### Key Takeaways

- Understood how Linux misconfigurations can create privilege escalation opportunities.
- Learned to identify common privilege escalation vectors.
- Practiced moving from a low-privileged account to root access.

### Screenshot

![Linux PrivEsc](./lab-02-linux-privesc/screenshot-01.png)

---

## 3. Linux Strength Training

**Platform:** TryHackMe  
**Focus:** Linux command-line fundamentals, file analysis, cryptography, and database interaction.

### Lab Overview

Reinforced essential Linux command-line skills through practical exercises and a final challenge involving hidden flags.

### Techniques Practiced

- **File Discovery:** Used `find` to search by filename, size, user, group, and modification date.
- **File Manipulation:** Practiced common file and directory operations.
- **Hash Analysis:** Worked with file hashes and related command-line tools.
- **Encoding:** Decoded Base64 data.
- **Cryptography:** Used GPG for encryption and decryption.
- **Password Cracking:** Used John the Ripper to crack encrypted GPG files.
- **Database Analysis:** Read and queried SQL databases from the command line.
- **Final Challenge:** Applied the acquired skills to retrieve hidden flags.

### Key Takeaways

- Improved Linux command-line proficiency.
- Practiced file discovery and data analysis.
- Strengthened understanding of hashing, encoding, encryption, and database interaction.

### Screenshot

![Linux Strength Training](./lab-03-linux-strength-training/screenshot-01.png)

---

## Overall Learning Outcomes

Through these three labs, I developed practical skills in:

- Linux system enumeration and penetration testing.
- SSH, SMB, and credential security.
- Password attacks and SSH key cracking.
- Linux privilege escalation through misconfigurations.
- Sudo, SUID/SGID, cron jobs, and NFS exploitation.
- Linux command-line operations and file analysis.
- Hashing, Base64, GPG encryption, and SQL database interaction.

**Assignment Status:** Completed