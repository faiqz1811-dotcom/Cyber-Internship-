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


## Day 4 - Linux Fundamentals and Command Practice

### 1. Introduction

Linux is an open-source operating system widely used in servers, networking, and cybersecurity. Kali Linux provides a command-line terminal where users can manage files, directories, permissions, and software packages.

### 2. Linux File System

Linux uses a hierarchical file system. Some important directories are:

| Directory | Purpose |
|---|---|
| `/` | Root directory and starting point of the file system |
| `/home` | Stores users' personal files and folders |
| `/etc` | Contains system configuration files |
| `/var` | Stores variable data such as logs and cache files |

### 3. Basic Linux Commands

The following commands are commonly used to manage files, directories, and the Linux system.

| Command | Purpose |
|---|---|
| `pwd` | Shows the current directory |
| `ls` | Lists files and directories |
| `ls -la` | Shows all files including hidden files |
| `cd` | Changes the current directory |
| `cd ..` | Moves to the parent directory |
| `mkdir` | Creates a new directory |
| `touch` | Creates an empty file |
| `cat` | Displays file contents |
| `cp` | Copies files or directories |
| `mv` | Moves or renames files |
| `rm` | Removes files |
| `rmdir` | Removes an empty directory |
| `clear` | Clears the terminal screen |
| `whoami` | Displays the current username |
| `id` | Displays user and group information |
| `uname -a` | Shows system information |
| `ip a` | Displays network interfaces and IP addresses |
| `chmod` | Changes file permissions |
| `chown` | Changes file ownership |
| `sudo` | Runs a command with elevated privileges |

### 4. File and Directory Practice

I practiced creating a directory, creating a file, writing text, and reading its contents.

**Commands used:**

```bash
mkdir practice
cd practice
touch notes.txt
echo "Linux command practice" > notes.txt
cat notes.txt
```

**Purpose:**

- `mkdir` creates a folder.
- `cd` enters the folder.
- `touch` creates a file.
- `echo` writes text into the file.
- `cat` displays the file contents.

### 5. Linux File Permissions

Linux uses file permissions to control who can read, write, or execute a file.

The `chmod` command changes file permissions.

**Example:**

```bash
chmod 755 notes.txt
ls -l notes.txt
```

**Meaning of 755:**

- Owner: Read, Write, Execute
- Group: Read, Execute
- Others: Read, Execute

The `chown` command changes file ownership. The `sudo` command allows authorized users to run administrative commands.

### 6. Package Management

APT (Advanced Package Tool) is used to manage software packages in Kali Linux.

**Commands:**

```bash
sudo apt update
sudo apt install nmap
```

- `sudo apt update` refreshes package information.
- `sudo apt install nmap` installs the Nmap package.

Nmap is a network scanning tool used for authorized network discovery and security testing.

### 7. TryHackMe - Linux Fundamentals Part 1

I used TryHackMe to improve my understanding of Linux commands and the Linux environment.

**Room:** Linux Fundamentals Part 1

**Link:** https://tryhackme.com/room/linuxfundamentalspart1

### 8. Conclusion

In this task, I learned basic Linux commands, file system structure, file management, permissions, and package installation. These skills are important for working with Linux systems and building a foundation in cybersecurity.



## Day 5 - Practical Networking and Subnetting

### 1. Introduction

Practical networking helps us understand how devices communicate over a network. Tools like ping, traceroute, netstat, nslookup, and dig are useful for network troubleshooting and cybersecurity.

### 2. Ping Command

The `ping` command checks whether a remote device or website is reachable and measures response time.

**Command:**

```bash
ping -c 4 google.com
```

**Purpose:**

- Checks network connectivity.
- Shows response time.
- Displays packet loss information.

### 3. Traceroute Command

The `traceroute` command shows the network path taken by packets to reach a destination.

**Command:**

```bash
traceroute google.com
```

**Purpose:**

- Shows network hops between your computer and the destination.
- Helps identify possible network delays or routing issues.

### 4. DNS Lookup - nslookup and dig

DNS (Domain Name System) converts domain names into IP addresses.

**Using nslookup:**

```bash
nslookup google.com
```

**Using dig:**

```bash
dig google.com
```

**Purpose:**

- Finds the IP address associated with a domain.
- Helps understand DNS resolution.

### 5. Netstat Command

The `netstat` command displays network connections and network statistics.

**Command:**

```bash
netstat -tun
```

**Purpose:**

- Displays TCP and UDP connections.
- Shows local and remote addresses.
- Helps monitor network activity.

To display listening ports, use:

```bash
netstat -tuln
```

### 6. Basic Subnetting

Subnetting is the process of dividing a large network into smaller networks.

An IPv4 address contains 32 bits. These bits are divided into network bits and host bits.

**CIDR Notation:**

CIDR (Classless Inter-Domain Routing) represents the network portion of an IP address using slash notation.

**Example: `/24`**

- Network bits: 24
- Host bits: 8
- Total IP addresses: 256
- Usable host addresses: 254

#### Solved Example: How many usable hosts are in a /24 network?

**Given:**

Network: `192.168.1.0/24`

**Step 1: Find host bits**

32 - 24 = 8 host bits

**Step 2: Calculate total addresses**

2⁸ = 256

**Step 3: Calculate usable hosts**

256 - 2 = 254

We subtract 2 because one address is reserved for the network address and one for the broadcast address.

**Final Answer:**

A `/24` network has 256 total IP addresses and 254 usable host addresses.

| Address Type | IP Address |
|---|---|
| Network Address | 192.168.1.0 |
| First Usable IP | 192.168.1.1 |
| Last Usable IP | 192.168.1.254 |
| Broadcast Address | 192.168.1.255 |

### 7. Conclusion

In this task, I learned how to check network connectivity, trace network routes, perform DNS lookups, and view network connections. I also learned basic subnetting and CIDR notation. These concepts are important foundations for network security and penetration testing.


## Day 6 - Metasploitable 2 Setup and Virtual Lab Configuration

### 1. Introduction

A virtual lab is an isolated environment used to practice cybersecurity and ethical hacking safely.

In this task, I set up Kali Linux and Metasploitable 2 as virtual machines using VirtualBox.

### 2. Metasploitable 2

Metasploitable 2 is an intentionally vulnerable Linux virtual machine designed for cybersecurity training and security testing.

It provides a safe target for learning network security concepts in an isolated lab.

### 3. VirtualBox Network Configuration

Both Kali Linux and Metasploitable 2 need to be connected to the same virtual network.

I configured their network settings using VirtualBox so they could communicate with each other.

**Network Type:** Host-Only / NAT Network

### 4. Starting Both Virtual Machines

I started Kali Linux and Metasploitable 2 in VirtualBox.

Both virtual machines were connected to the same virtual network for communication.

### 5. Checking Target IP Address

The target machine's IP address can be checked from its terminal using:

```bash
ifconfig
```

The IP address is required to identify the target machine within the virtual lab.

### 6. Testing Network Connectivity

I used the ping command from Kali Linux to check connectivity with the target machine.

**Command:**

```bash
ping -c 4 TARGET_IP
```

Replace `TARGET_IP` with the actual IP address of Metasploitable 2.

A successful ping response confirms that both virtual machines can communicate over the virtual network.

### 7. Conclusion

In this task, I learned how to create a virtual cybersecurity lab using Kali Linux and Metasploitable 2. I also configured virtual network settings and tested connectivity between both machines using the ping command.


## Day 7 - Reconnaissance and OSINT

### 1. Introduction

Reconnaissance is the first phase of ethical hacking. It involves collecting publicly available information about a target before security testing.

OSINT (Open Source Intelligence) means collecting information from publicly available sources.

For this task, I studied passive reconnaissance techniques and OSINT tools.

### 2. WHOIS Lookup

WHOIS is a service used to find publicly available domain registration information.

**Command:**

```bash
whois example.com
```

**Purpose:**

- Checks domain registration information.
- Shows registrar details.
- May show registration and expiry dates.
- May show registrant information if it is publicly available.

**WHOIS Findings:**

- Domain: `example.com`
- Registrar: Not recorded
- Registration Date: Not recorded
- Expiry Date: Not recorded
- Registrant Information: Public or Privacy Protected

### 3. Google Dorking

Google Dorking uses advanced search operators to find specific publicly indexed information.

I studied the following three search operators using a test domain.

**Dork 1 - Site Search**

```text
site:example.com
```

Purpose: Finds pages indexed by Google from a specific domain.

**Dork 2 - File Type Search**

```text
site:example.com filetype:pdf
```

Purpose: Finds PDF files indexed from a specific domain.

**Dork 3 - URL Search**

```text
site:example.com inurl:login
```

Purpose: Searches for indexed pages containing the word login in their URL.

### 4. theHarvester

theHarvester is an OSINT tool used to collect publicly available information such as email addresses, subdomains, and hostnames.

**Command:**

```bash
theHarvester -d example.com -b crtsh
```

**Purpose:**

- Collects publicly available domain information.
- Helps identify subdomains.
- May discover publicly listed email addresses.
- Uses selected public information sources.

**Findings:**

- Domain: `example.com`
- Emails Found: Not recorded
- Subdomains Found: Not recorded
- Other Information: Not recorded

**Note:** Results depend on the domain and the selected data source.

### 5. Recon Notes

I organized the collected information in a reconnaissance notes file.

**Command:**

```bash
nano recon-notes.txt
```

I recorded the following information:

- Domain information from WHOIS
- Google Dorking queries
- theHarvester results
- Discovered public subdomains
- Publicly available email information

### 6. OSINT Tools and Resources

I explored the following publicly available OSINT resources:

| Tool | Purpose |
|---|---|
| Shodan | Searches publicly exposed internet-connected devices |
| crt.sh | Searches certificate transparency records |
| DNSDumpster | Provides DNS and subdomain information |
| OSINT Framework | Directory of OSINT tools |
| Hunter.io | Public business email discovery |
| Wayback Machine | Views archived website versions |

### 7. Practical Learning - TryHackMe

I used TryHackMe to improve my understanding of reconnaissance and OSINT techniques.

**Rooms Studied:**

- OhSINT
- Google Dorking
- Shodan.io

### 8. Conclusion

In this task, I learned the basics of reconnaissance and OSINT. I practiced WHOIS lookups, Google search operators, and theHarvester. I also explored different public OSINT resources and learned how to organize reconnaissance findings.


## Day 8 - Nmap Active Scanning

### 1. Introduction

Nmap (Network Mapper) is a network scanning tool used to discover active hosts, identify open ports, and detect services running on a target system.

In this task, I studied Nmap scanning techniques using my Metasploitable 2 virtual machine in an isolated lab environment.

### 2. Lab Environment

| Component | Details |
|---|---|
| Attacker Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Tool Used | Nmap |
| Network | Isolated Virtual Lab |
| Purpose | Host Discovery and Port Scanning |

### 3. Host Discovery

First, I studied how Nmap discovers active devices on a lab network.

**Command:**

```bash
nmap -sn <network>/24
```

**Purpose:**

- Checks which hosts are active on the network.
- Helps identify the target machine's IP address.
- Uses host discovery without performing a normal port scan.

**Observation:**

Host discovery helps identify active devices within the authorized lab network.

### 4. Port Scanning and Service Detection

After identifying the target IP, I studied how Nmap detects open ports and running services.

**Command:**

```bash
nmap -sV <target-ip>
```

**Purpose:**

- Identifies open TCP ports.
- Detects services running on open ports.
- Attempts to identify service versions.

**Observation:**

The scan provides information about accessible ports and the services associated with them.

### 5. Aggressive Scan Analysis

I studied the following command to understand Nmap's aggressive scan output.

**Command:**

```bash
nmap -A <target-ip>
```

The `-A` option enables several detection features:

- OS detection
- Service and version detection
- Default script scanning
- Traceroute

**Observation:**

Aggressive scanning provides additional information about the target system, including operating system details and detected services.

### 6. Open Ports and Services

Nmap scan results can be organized in the following table.

| Port | State | Service | Version |
|---|---|---|---|
| Actual scan result | Open | Detected service | Detected version |
| Actual scan result | Open | Detected service | Detected version |
| Actual scan result | Open | Detected service | Detected version |

**Note:** Actual port numbers and service versions should be recorded from the scan output. Avoid guessing results.

### 7. TryHackMe Practice

I studied the assigned TryHackMe material to improve my understanding of network scanning and Nmap.

**Learning Outcomes:**

- Learned the purpose of network scanning.
- Understood how Nmap identifies ports and services.
- Practiced interpreting scan results.

### 8. Findings and Analysis

During this practical task, I learned how to:

- Discover active hosts on a network.
- Identify open ports on a target machine.
- Detect running services and their versions.
- Understand the additional information provided by aggressive scanning.
- Organize scan results into a clear table.

Open ports indicate services that are accepting connections. Their security should be reviewed to identify possible risks.

### 9. Conclusion

This task improved my practical understanding of Nmap and active network scanning. I learned how to discover hosts, identify open ports, and detect service information on my Metasploitable 2 lab machine.

All scanning activities were performed within my isolated virtual lab for educational purposes.
