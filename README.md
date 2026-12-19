# **CYBER SECURITY INTERNSHIP**

## **Day 1** - **Introduction to Cyber Security**

### Topics covered:
- Introduction to Cyber Security
- CIA Triad
- Types of Hackers
- Five Phases of Ethical Hacking
- Penetration Testing vs Vulnerability Assessment
- Cybersecurity Career Fields

### Practical Work
Completed TryHackMe learning rooms:
- Pentesting Fundamentals
- Offensive Security Intro
- Careers in Cyber


## Day 2 - Networking Fundamentals

### 1. Introduction to Networking

Computer networking is the process of connecting two or more devices to share data and resources. It is an important foundation of cybersecurity because it helps us understand how devices communicate.

### 2. IP Address (IPv4 vs IPv6)

An IP address is a logical address assigned to a device on a network. It helps devices communicate with each other.

- **IPv4:** Uses 32-bit addresses written in four numbers separated by dots. Example: `192.168.1.10`
- **IPv6:** Uses 128-bit addresses written in hexadecimal and separated by colons. Example: `2001:db8::1`

### 3. MAC Address

A MAC (Media Access Control) address is a hardware address assigned to a network interface. It is used to identify a device on a local network.

**Example:** `00:1A:2B:3C:4D:5E`

**Difference:** IP addresses are logical addresses and can change, while MAC addresses are generally assigned to the network interface.

### 4. Finding the Private IP Address

A private IP address is used inside a local network, such as a home or university Wi-Fi network.

- **Windows command:** `ipconfig`
- **Linux command:** `ip a`
- **My Private IP Address:** `192.168.1.7`

### 5. OSI Model - 7 Layers

The OSI (Open Systems Interconnection) model explains how data travels between network devices. It has seven layers.

| Layer | Name | Function | Example |
|---|---|---|---|
| 7 | Application | Provides network services to users | HTTP, Web Browser |
| 6 | Presentation | Handles data format and encryption | Data Encryption |
| 5 | Session | Creates and manages communication sessions | Login Session |
| 4 | Transport | Delivers data between devices | TCP, UDP |
| 3 | Network | Handles logical addressing and routing | IP, Router |
| 2 | Data Link | Transfers frames within a local network | Ethernet, MAC |
| 1 | Physical | Transmits raw bits through physical media | Cables, Signals |

**OSI Layer Order:**

Application → Presentation → Session → Transport → Network → Data Link → Physical

### 6. Common Network Ports and Services

A port number identifies a specific service or application on a device.

| Port | Service | Purpose |
|---|---|---|
| 20 | FTP Data | Transfers FTP data |
| 21 | FTP Control | Controls FTP connections |
| 22 | SSH | Secure remote access |
| 23 | Telnet | Remote command-line access |
| 25 | SMTP | Sends emails |
| 53 | DNS | Converts domain names into IP addresses |
| 80 | HTTP | Web communication |
| 110 | POP3 | Receives emails |
| 143 | IMAP | Accesses and manages emails |
| 443 | HTTPS | Secure web communication |

### 7. TCP vs UDP

TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) are transport-layer protocols.

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Provides reliable data delivery | Does not guarantee data delivery |
| Uses acknowledgements and retransmission | Does not use built-in acknowledgements or retransmission |
| Generally has more overhead | Generally has less overhead |

**Examples:**
- **TCP:** Web browsing and file transfers
- **UDP:** Live streaming and online gaming

### 8. Practical Learning - TryHackMe Rooms

I used TryHackMe to improve my practical understanding of networking concepts.

**Completed Rooms:**
- What is Networking?
- Introductory Networking
- Networking Concepts

### 9. Conclusion

Networking is an important part of cybersecurity. Understanding IP addresses, MAC addresses, ports, TCP, UDP, and the OSI model helps security professionals understand how devices communicate and how networks can be protected.


## Day 3 - Kali Linux Installation and Virtual Lab Setup

### 1. Introduction

A virtual lab is an environment where we can practice cybersecurity and ethical hacking safely without affecting our main operating system.

In this task, I installed VirtualBox and set up Kali Linux as a virtual machine.

### 2. VirtualBox Installation

VirtualBox is virtualization software that allows users to run another operating system inside their computer.

I installed VirtualBox to create and manage my Kali Linux virtual machine.

**Download Link:** https://www.virtualbox.org/wiki/Downloads

### 3. Kali Linux Installation

Kali Linux is a Linux-based operating system designed for cybersecurity, penetration testing, and security research.

I downloaded the pre-built Kali Linux VirtualBox image and imported it into VirtualBox.

**Download Link:** https://www.kali.org/get-kali/#kali-virtual-machines

### 4. Starting Kali Linux

After importing the virtual machine, I started Kali Linux and logged in successfully.

The Kali desktop provides access to various tools and applications used for cybersecurity learning.

### 5. Basic Linux Commands

I opened the terminal in Kali Linux and practiced the following commands.

**Command 1: `whoami`**

This command displays the username of the currently logged-in user.

**Command 2: `ip a`**

This command displays network interfaces and their IP addresses.

**Command 3: `sudo apt update`**

This command updates the package information from configured software repositories.

### 6. TryHackMe - Linux Fundamentals Part 1

I used TryHackMe to improve my understanding of Linux basics and command-line operations.

**Room:** Linux Fundamentals Part 1

**Link:** https://tryhackme.com/room/linuxfundamentalspart1

### 7. Errors Faced During Installation

No major errors were faced during the installation process.

### 8. Conclusion

In this task, I learned how to set up a virtual lab using VirtualBox and Kali Linux. I also practiced basic Linux commands and explored the terminal environment. This setup will help me practice cybersecurity concepts in a controlled virtual environment.
