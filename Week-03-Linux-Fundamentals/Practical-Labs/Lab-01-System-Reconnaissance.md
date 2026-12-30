# Lab 01 — Linux System Reconnaissance

## 1. Lab Overview

| Field | Details |
|---|---|
| Lab Number | 01 |
| Lab Title | Linux System Reconnaissance |
| Operating System | Kali Linux |
| Category | Linux Fundamentals / SOC Operations |
| Difficulty | Beginner |
| Focus | System and network information gathering |

## 2. Objective

The objective of this practical lab was to understand how to collect basic system and network information from a Linux machine using command-line tools.

This activity introduced essential reconnaissance commands that a SOC Analyst can use during initial system investigation.

The lab focused on identifying:

- Current logged-in user.
- User identity and group information.
- System hostname.
- Current working directory.
- Linux kernel and system information.
- System uptime.
- Network interfaces and IP addresses.
- Network routes.
- Network interface status.

## 3. Tools and Commands Used

| Command | Purpose |
|---|---|
| `whoami` | Displays the current username |
| `id` | Displays user ID and group information |
| `hostname` | Displays the system hostname |
| `pwd` | Displays the current working directory |
| `uname -a` | Displays kernel and system information |
| `uptime` | Displays system uptime and load averages |
| `ip -br addr` | Displays network interfaces in brief format |
| `ip addr` | Displays detailed network interface information |
| `ip route` | Displays the routing table |
| `ip link` | Displays network interface status and link information |

## 4. Practical Procedure

### Task 1 — Identify Current User and System Information

Commands executed:

```bash
whoami
id
hostname
pwd
```

**Purpose:**

These commands identify the current user, associated groups, system hostname, and current working directory.

**Security Relevance:**

SOC Analysts should understand which account is being used during an investigation and whether the account has elevated privileges.

### Task 2 — Identify Kernel and System Information

Commands executed:

```bash
uname -a
uptime
```

**Purpose:**

- `uname -a` displays kernel and system information.
- `uptime` displays how long the system has been running, along with load averages.

**Security Relevance:**

Kernel information helps identify the operating system environment. Uptime can provide context when investigating unexpected restarts or system availability issues.

### Task 3 — Identify Network Interfaces

Commands executed:

```bash
ip -br addr
ip addr
```

**Purpose:**

These commands display network interfaces and their assigned IP addresses.

The brief command provides a compact overview, while the detailed command displays additional interface information.

**Security Relevance:**

Network interface information helps analysts identify the machine's network connectivity and understand which interfaces are active.

### Task 4 — Investigate Network Routes

Commands executed:

```bash
ip route
ip link
```

**Purpose:**

- `ip route` displays configured network routes, including the default route when present.
- `ip link` displays network interface status and link-layer information.

**Security Relevance:**

Routing information helps analysts understand how a Linux machine communicates with other networks. Interface information helps identify active and inactive network connections.

## 5. Observations and Findings

During this lab, the following types of information were collected:

| Investigation Area | Observation |
|---|---|
| User Information | Current Linux username and identity information were displayed |
| Group Information | User ID and group membership were inspected |
| Host Information | System hostname was identified |
| Working Directory | Current directory was displayed |
| Kernel Information | Kernel and system details were collected |
| System Uptime | System uptime and load averages were displayed |
| Network Interfaces | Interface names, status, and IP addresses were inspected |
| Routing Information | Configured network routes were displayed |
| Link Information | Network interface link status was examined |

### VirtualBox Network Environment

The Kali Linux environment used VirtualBox networking.

The observed network configuration included:

- `eth0` — VirtualBox NAT network, previously observed with `10.0.2.15/24`.
- `eth1` — VirtualBox Host-Only network, previously observed with `192.168.56.101/24`.

These addresses describe the environment observed during the practical work and may change if the VirtualBox network configuration changes.

## 6. SOC Analyst Perspective

System reconnaissance is an important first step during security investigations.

A SOC Analyst may use these commands to:

1. Identify the system being investigated.
2. Determine which user account is active.
3. Understand user privileges.
4. Identify the operating system and kernel.
5. Inspect available network interfaces.
6. Understand network routing.
7. Collect baseline system information.

### Real-World Application

When investigating a potentially compromised Linux server, an analyst may first collect system identity, user, uptime, and network configuration information.

This provides context for later investigation of suspicious processes, network connections, authentication events, and system logs.

## 7. Key Learning Outcomes

After completing this lab, I learned:

- How to identify the current Linux user.
- How to inspect user IDs and group membership.
- How to identify a Linux system's hostname.
- How to collect kernel and uptime information.
- How to inspect network interfaces.
- How to identify IP addresses assigned to interfaces.
- How to inspect the Linux routing table.
- How to check network interface status.
- Why system reconnaissance is useful during SOC investigations.

## 8. Conclusion

This lab introduced essential Linux system and network reconnaissance commands.

By using basic command-line utilities, I collected information about the current user, system identity, kernel, uptime, network interfaces, and routing configuration.

These skills provide a foundation for more advanced Linux security investigations, including user activity analysis, process investigation, network monitoring, and log analysis.

**Lab 01 Status:** Practical reconnaissance exercises completed and documented.

## 9. Evidence

Screenshots for this lab are stored in the Week 03 Screenshots directory.

| Screenshot | Description |
|---|---|
| `01-system-user-information.png` | User identity, hostname, and working directory |
| `02-kernel-system-information.png` | Kernel and system uptime information |
| `03-network-interface-information.png` | Network interfaces and IP addresses |
| `04-network-routing-information.png` | Routing table and interface link information |
