# Lab 05 — Linux Network and Port Investigation

## 1. Lab Overview

| Field | Details |
|---|---|
| Lab Number | 05 |
| Lab Title | Linux Network and Port Investigation |
| Operating System | Kali Linux |
| Category | Network Security / SOC Investigation |
| Difficulty | Beginner |
| Focus | Network interfaces, listening ports, and active connections |

## 2. Objective

The objective of this lab was to investigate Linux network configuration, listening ports, and active network connections using command-line tools.

Network investigation is important for SOC Analysts because suspicious network connections may indicate unauthorized communication, exposed services, or potentially malicious activity.

The lab focused on:

- Identifying network interfaces.
- Reviewing IP addresses.
- Inspecting network routing.
- Identifying listening TCP and UDP sockets.
- Reviewing active network connections.
- Understanding the relationship between ports and services.

## 3. Tools and Commands Used

| Command | Purpose |
|---|---|
| `ip -br addr` | Displays network interfaces and IP addresses in brief format |
| `ip route` | Displays the routing table |
| `ip link` | Displays network interface link information |
| `sudo ss -tulnp` | Displays listening TCP and UDP sockets with process information where available |
| `sudo ss -tunap` | Displays TCP and UDP sockets, including process information where available |
| `ss -tan` | Displays TCP sockets, including listening and non-listening states |

## 4. Practical Procedure

### Task 1 — Identify Network Interfaces and IP Addresses

Command executed:

```bash
ip -br addr
```

For more detailed information:

```bash
ip addr
```

**Purpose:**

These commands display available network interfaces and their assigned IP addresses.

The brief output makes it easier to identify interface names, operational states, and assigned addresses.

**Security Relevance:**

SOC Analysts need to understand which network interfaces are active and which IP addresses belong to the investigated system.

### Task 2 — Investigate Network Routing

Commands executed:

```bash
ip route
ip link
```

**Purpose:**

- `ip route` displays configured network routes and the default gateway when present.
- `ip link` displays interface state and link-layer information.

**Security Relevance:**

Routing information helps analysts understand how a system communicates with other networks.

Unexpected routing changes may require investigation.

### Task 3 — Investigate Listening Ports

Command executed:

```bash
sudo ss -tulnp
```

**Purpose:**

This command displays listening TCP and UDP sockets.

Options used:

| Option | Meaning |
|---|---|
| `-t` | TCP sockets |
| `-u` | UDP sockets |
| `-l` | Listening sockets |
| `-n` | Numeric addresses and port numbers |
| `-p` | Process information, when available |

**Important Observation:**

During the practical exercise, the command displayed its column headings but no listening socket entries.

This indicated that no listening TCP or UDP sockets were reported by that command at the time of the check.

An empty result is a valid observation and does not indicate that the command failed.

### Task 4 — Investigate Network Connections

Command executed:

```bash
sudo ss -tunap
```

**Purpose:**

This command provides information about TCP and UDP sockets, including socket states and process details where available.

It can help identify:

- Local addresses.
- Remote addresses.
- Port numbers.
- TCP connection states.
- Associated processes, when available.

**Security Relevance:**

SOC Analysts can use this information to investigate unexpected network communication and identify processes associated with network sockets.

### Task 5 — Review TCP Socket Information

Command executed:

```bash
ss -tan
```

**Purpose:**

This command displays TCP sockets using numeric addresses and port numbers.

It includes listening and non-listening TCP socket states.

**Security Relevance:**

Reviewing TCP socket information helps analysts understand current connection activity and identify unusual network behavior.

## 5. Observations and Findings

During this lab, the following activities were performed:

| Investigation Area | Observation |
|---|---|
| Network Interfaces | Interface names and assigned IP addresses were inspected |
| Routing Information | Configured network routes were examined |
| Link Information | Network interface states were reviewed |
| Listening Ports | Listening TCP and UDP sockets were checked |
| Listening Socket Result | The command displayed headings without listening socket entries at the time of the check |
| Network Connections | TCP and UDP socket information was examined |
| TCP Socket Information | TCP socket states were reviewed |

### VirtualBox Network Environment

The Kali Linux environment used VirtualBox networking.

The previously observed configuration included:

- `eth0` — NAT network, observed with `10.0.2.15/24`.
- `eth1` — Host-Only network, observed with `192.168.56.101/24`.

These addresses may change depending on the VirtualBox network configuration.

## 6. SOC Analyst Perspective

Network and port investigation is an important part of endpoint security monitoring.

A SOC Analyst may investigate:

- Unexpected listening ports.
- Unknown services accepting network connections.
- Unusual remote IP addresses.
- Suspicious outbound connections.
- Unexpected changes to network interfaces.
- Unusual routing configurations.
- Processes associated with network communication.

### Real-World Application

If an alert reports an unexpected listening service, an analyst may begin with:

```bash
sudo ss -tulnp
```

To investigate active TCP and UDP socket information:

```bash
sudo ss -tunap
```

To inspect the system's network configuration:

```bash
ip -br addr
ip route
```

The analyst can then correlate the findings with process information, service configuration, and system logs.

**Important:** An unfamiliar port or connection is not automatically malicious. Its purpose, owning process, expected network behavior, and surrounding evidence must be investigated.

## 7. Key Learning Outcomes

After completing this lab, I learned:

- How to inspect Linux network interfaces.
- How to identify assigned IP addresses.
- How to inspect routing information.
- How to check interface link status.
- How to identify listening TCP and UDP sockets.
- How to inspect active network socket information.
- How to review TCP socket states.
- How to use the `ss` command for network investigation.
- Why network and port monitoring matters in SOC operations.

## 8. Conclusion

This lab introduced Linux network and port investigation using the `ip` and `ss` command-line utilities.

I practiced inspecting network interfaces, routing information, listening sockets, and network connection details.

These skills are useful for investigating exposed services, unexpected network communication, and suspicious processes during SOC investigations.

**Lab 05 Status:** Network and port investigation exercises completed and documented.

## 9. Evidence

Screenshots for this lab are stored in the Week 03 Screenshots directory.

| Screenshot | Description |
|---|---|
| `19-listening-ports-investigation.png` | Listening TCP and UDP socket investigation |
| `20-active-network-connections.png` | TCP and UDP connection investigation |
| `21-network-interface-and-routing-analysis.png` | Network interfaces and routing information |
