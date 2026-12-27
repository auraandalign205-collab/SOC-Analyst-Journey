# Nmap Scanning – Practical Lab

## 1. Lab Overview

**Topic:** Network Discovery and Port Scanning  
**Category:** Networking Fundamentals – Week 02

**Tools Used:**
- Kali Linux
- Nmap
- VirtualBox
- Terminal

## 2. Objectives

- Discover active devices on a local network.
- Identify open, closed, and filtered ports.
- Perform TCP and UDP scans.
- Detect service versions and possible operating systems.
- Understand Nmap results from a SOC Analyst perspective.

## 3. Nmap Fundamentals

Nmap stands for Network Mapper.

It is a network scanning tool used to discover hosts, identify open ports, detect services, and perform network security assessments.

### 3.1 Important Nmap Options

| Option | Purpose |
|---|---|
| `-sn` | Host discovery without port scanning |
| `-sV` | Service and version detection |
| `-O` | Operating system detection |
| `-p` | Specify ports |
| `-sS` | TCP SYN scan |
| `-sU` | UDP scan |
| `-p-` | Scan all TCP ports |
| `-A` | Enable advanced detection features |

## 4. Lab Environment

The practical environment used Kali Linux in VirtualBox.

| Interface | IP Address | Purpose |
|---|---|---|
| eth0 | 10.0.2.15/24 | NAT internet connectivity |
| eth1 | 192.168.56.101/24 | Host-only network |

**Target IP:** `192.168.56.100`

The target was scanned within the local VirtualBox host-only lab network.

## 5. Practical Lab 1 – Host Discovery

### Command

```bash
nmap -sn 192.168.56.0/24
```

**Purpose:** Identifies active hosts without performing a port scan.

### Observed Results

| IP Address | Status | Observation |
|---|---|---|
| 192.168.56.1 | Up | VirtualBox host-only interface |
| 192.168.56.100 | Up | VirtualBox virtual network device; exact identity unconfirmed |
| 192.168.56.101 | Up | Kali Linux system |

**Result:** Three hosts were reported as active.

## 6. Practical Lab 2 – Basic Port Scan

### Command

```bash
nmap 192.168.56.100
```

**Purpose:** Scans the default 1,000 TCP ports.

**Observed Result:** All 1,000 scanned TCP ports were reported closed.

## 7. Practical Lab 3 – Service and Version Detection

### Command

```bash
nmap -sV 192.168.56.100
```

**Purpose:** Attempts to identify services and their versions.

**Observed Result:** The scanned ports were closed, so no active services were identified.

## 8. Practical Lab 4 – Operating System Detection

### Command

```bash
sudo nmap -O 192.168.56.100
```

**Purpose:** Attempts to identify the target operating system using network behavior.

**Observed Result:**
- Nmap displayed several possible OS guesses.
- Guesses had approximately 92% confidence.
- Nmap warned that identification was unreliable because it did not find the required combination of open and closed ports.

**Security Observation:** An OS guess is not confirmed identification. Results must be interpreted carefully.

## 9. Practical Lab 5 – Specific Port Scanning

### Command

```bash
nmap -p 22,80,443,8080 192.168.56.100
```

**Purpose:** Scans selected ports commonly associated with SSH, HTTP, HTTPS, and alternative web services.

**Observed Result:** All four selected ports were closed.

## 10. Practical Lab 6 – TCP SYN Scan

### Command

```bash
sudo nmap -sS -p 1-100 192.168.56.100
```

**Purpose:** Performs a TCP SYN scan on ports 1–100.

**Observed Result:** All 100 scanned ports were closed.

## 11. Practical Lab 7 – Full TCP Port Scan

### Command

```bash
sudo nmap -p- 192.168.56.100
```

**Purpose:** Scans all 65,535 TCP ports.

**Observed Result:**
- All 65,535 TCP ports were closed.
- Scan duration was approximately 38.5 seconds.

## 12. Practical Lab 8 – UDP Scan

### Command

```bash
sudo nmap -sU -p 53,67,68,123 192.168.56.100
```

**Purpose:** Checks selected UDP ports.

**Observed Results:**

| Port | Service | State |
|---|---|---|
| 53 | DNS | Closed |
| 67 | DHCP Server | Open\|Filtered |
| 68 | DHCP Client | Closed |
| 123 | NTP | Closed |

**Important:** `open|filtered` does not confirm that a service is open. Nmap could not determine whether the port was open or filtered.

## 13. Practical Lab 9 – Service Detection on Selected Ports

### Command

```bash
sudo nmap -sV -p 22,80,443,8080 192.168.56.100
```

**Observed Result:** All selected ports were closed, and no running services were identified.

Port labels shown by Nmap are not proof that a service is running.

## 14. Nmap Port States

| State | Meaning |
|---|---|
| Open | A service is listening on the port |
| Closed | Target is reachable, but no service is listening |
| Filtered | Filtering prevents Nmap from determining the state |
| Unfiltered | Port is reachable, but open/closed status is undetermined |

## 15. SOC Analyst Relevance

Nmap knowledge helps SOC Analysts understand:

- Network reconnaissance.
- Unexpected open ports.
- Exposed services.
- Unauthorized network discovery.
- Suspicious port scanning activity.
- Changes in an organization's network attack surface.

A scan should be correlated with firewall, endpoint, and network logs before being classified as malicious.

## 16. Key Learning Points

1. Nmap discovers hosts and scans network ports.
2. `-sn` performs host discovery without a port scan.
3. `-sV` attempts service and version detection.
4. `-O` attempts operating system detection.
5. `-sS` performs a TCP SYN scan.
6. `-sU` performs a UDP scan.
7. `-p-` scans all TCP ports.
8. Closed ports do not indicate that a service is listening.
9. `open|filtered` is an uncertain result.
10. OS detection results must be treated as estimates.

## 17. Conclusion

This lab provided hands-on experience with host discovery, TCP scanning, UDP scanning, service detection, and OS detection using Nmap.

The target responded to host discovery, but all 1,000 default TCP ports and all 65,535 TCP ports were reported closed. The selected UDP scan also returned an uncertain `open|filtered` result for port 67.

These skills are
