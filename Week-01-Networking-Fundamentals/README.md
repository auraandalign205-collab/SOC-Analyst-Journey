# Week 01 — Networking Fundamentals
### SOC Analyst Learning Journey | Network Security & Traffic Analysis

![Networking](https://img.shields.io/badge/Domain-Network%20Security-blue)
![Learning](https://img.shields.io/badge/Week-01-purple)
![Level](https://img.shields.io/badge/Level-Beginner-green)
![Track](https://img.shields.io/badge/Track-SOC%20Analyst-red)

---

## 1. Introduction

Networking is one of the fundamental knowledge areas required for a Security Operations Center (SOC) Analyst.

Computers, servers, applications, and security devices communicate through networks. Understanding how this communication works allows security analysts to investigate suspicious connections, identify unusual traffic, recognize potential attacks, and understand how information moves between systems.

This week focuses on developing a strong foundation in networking concepts, communication models, protocols, addressing, and network infrastructure.

The learning process combines theoretical study, practical examples, packet analysis, and security-focused scenarios.

## 2. Learning Objectives

By completing this module, I aim to understand how to:

- Explain fundamental networking concepts.
- Describe the seven layers of the OSI model.
- Understand the TCP/IP communication model.
- Identify protocols operating at different network layers.
- Explain encapsulation and decapsulation.
- Differentiate TCP and UDP.
- Analyze the TCP three-way handshake.
- Recognize common TCP flags and their purposes.
- Understand IPv4 addressing and private IP ranges.
- Calculate IPv4 subnets using CIDR notation.
- Understand IPv6 addressing.
- Explain MAC addresses and OUI.
- Differentiate network devices.
- Understand TTL and packet forwarding.
- Apply networking knowledge to defensive security investigations.

---

## 3. Topics Covered

### 3.1 Networking Fundamentals
- What is a computer network?
- What is a protocol?
- How network devices communicate.
- IP addresses, MAC addresses, and ports.
- Client-server communication.

### 3.2 OSI Reference Model
- Seven OSI layers.
- Responsibilities of each layer.
- Protocols associated with each layer.
- Protocol Data Units (PDUs).
- Network communication from application to physical transmission.

### 3.3 TCP/IP Model
- Application layer.
- Transport layer.
- Internet layer.
- Network Access layer.
- Relationship between OSI and TCP/IP models.

### 3.4 Encapsulation and Decapsulation
- Application data.
- TCP segments and UDP datagrams.
- IP packets.
- Ethernet frames.
- Physical transmission as bits.
- Header information and addressing.

### 3.5 TCP and UDP
- Transmission Control Protocol.
- User Datagram Protocol.
- Connection-oriented and connectionless communication.
- Reliability, acknowledgment, retransmission, and ordering.
- Common applications of TCP and UDP.

### 3.6 TCP Connection Management
- SYN, SYN-ACK, ACK.
- TCP three-way handshake.
- Connection termination using FIN and ACK.
- RST, PSH, and URG flags.
- SYN flood attacks.
- TCP port scanning indicators.

### 3.7 IPv4 Addressing
- IPv4 structure and 32-bit addressing.
- Four octets.
- Network and host portions.
- Public and private IP addresses.
- Loopback, APIPA, broadcast, unspecified, and multicast addresses.

### 3.8 Subnetting and CIDR
- Network bits and host bits.
- Subnet masks.
- CIDR notation.
- Total address calculation.
- Usable host calculation.
- Block size.
- Network address.
- First and last usable addresses.
- Broadcast address.
- Subnetting examples from /24 to /30.

### 3.9 IPv6 Addressing
- 128-bit addressing.
- Hexadecimal representation.
- IPv6 address compression.
- Loopback and link-local addresses.
- Unique local addresses.
- Multicast communication.
- Differences between IPv4 and IPv6.

### 3.10 MAC Addressing
- Media Access Control.
- 48-bit MAC addresses.
- Hexadecimal representation.
- Organizationally Unique Identifier (OUI).
- MAC addressing in local network communication.

### 3.11 Network Devices
- Hub.
- Switch.
- Router.
- Differences in their functions.
- MAC-based switching and IP-based routing.

### 3.12 Time To Live (TTL)
- Meaning of TTL.
- TTL decrement at routers.
- Packet expiration.
- ICMP Time Exceeded messages.
- Common initial TTL values and their limitations.

---

## 4. Important Technical Reference

### OSI Layers and Protocol Mapping

| Layer | Name | Examples |
|---|---|---|
| 7 | Application | HTTP, HTTPS, DNS, SMTP, FTP, SSH, SMB |
| 6 | Presentation | TLS/SSL, data encoding, compression |
| 5 | Session | RPC, NetBIOS session services |
| 4 | Transport | TCP, UDP |
| 3 | Network | IPv4, IPv6, ICMP, IPsec |
| 2 | Data Link | Ethernet, ARP, MAC, VLAN |
| 1 | Physical | Cables, radio signals, physical interfaces |

*Note: Some protocols and technologies operate across multiple layers or do not fit perfectly into the OSI model. This table provides a practical learning mapping.*

### Protocol Data Units

| Layer | PDU |
|---|---|
| Application, Presentation, Session | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

### TCP/IP and OSI Mapping

| TCP/IP Model | OSI Layers |
|---|---|
| Application | 5, 6, 7 |
| Transport | 4 |
| Internet | 3 |
| Network Access | 1, 2 |

---

## 5. TCP vs UDP Reference

| Feature | TCP | UDP |
|---|---|---|
| Full Form | Transmission Control Protocol | User Datagram Protocol |
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable delivery mechanisms | Best effort |
| Acknowledgment | Yes | No transport-level delivery ACK |
| Ordering | Ordered delivery | No ordering guarantee |
| Retransmission | Supported | Not provided by UDP itself |
| Overhead | Higher | Lower |
| Examples | HTTPS, SSH, FTP | DNS queries, VoIP, streaming |

### TCP Three-Way Handshake

1. SYN — Client requests a connection.
2. SYN-ACK — Server acknowledges and responds.
3. ACK — Client acknowledges the server's response.

### TCP Flags

| Flag | Full Meaning | Purpose |
|---|---|---|
| SYN | Synchronize | Initiates a connection |
| ACK | Acknowledge | Acknowledges received data or connection information |
| FIN | Finish | Initiates graceful connection termination |
| RST | Reset | Resets or aborts a connection |
| PSH | Push | Requests prompt delivery of buffered data |
| URG | Urgent | Indicates urgent data information |

---

## 6. IPv4 and Subnetting Reference

### Private IPv4 Ranges

| Private Network | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | /8 |
| 172.16.0.0 – 172.31.255.255 | /12 |
| 192.168.0.0 – 192.168.255.255 | /16 |

### Common Subnet Sizes

| CIDR | Total Addresses | Usable Hosts |
|---|---:|---:|
| /24 | 256 | 254 |
| /25 | 128 | 126 |
| /26 | 64 | 62 |
| /27 | 32 | 30 |
| /28 | 16 | 14 |
| /29 | 8 | 6 |
| /30 | 4 | 2 |

### Subnetting Formulas

Host bits:

`32 - CIDR prefix`

Total addresses:

`2 ^ host bits`

Usable hosts in ordinary IPv4 subnets:

`Total addresses - 2`

The two normally reserved addresses are the network address and broadcast address.

### Worked Example

Given: `192.168.10.77/26`

- Host bits: 6
- Total addresses: 64
- Usable hosts: 62
- Network address: `192.168.10.64`
- First usable: `192.168.10.65`
- Last usable: `192.168.10.126`
- Broadcast: `192.168.10.127`

---

## 7. IPv6 and MAC Address Reference

### Important IPv6 Addresses

| Address / Range | Purpose |
|---|---|
| `::1` | Loopback |
| `fe80::/10` | Link-local |
| `fc00::/7` | Unique local |
| `2000::/3` | Global unicast |

IPv6 uses multicast instead of broadcast.

### MAC Address Structure

Example:

`00:1A:2B:3C:4D:5E`

- Total length: 48 bits.
- First 24 bits: Commonly identify the manufacturer through OUI.
- Remaining 24 bits: Interface identifier, subject to address assignment conventions.

---

## 8. Practical Learning and Tools

### Tools

| Tool | Purpose |
|---|---|
| Wireshark | Network packet capture and analysis |
| Windows Command Prompt | Basic network troubleshooting |
| Local Wi-Fi interface | Capturing network traffic |

### Practical Activities

The following activities were performed during the networking learning process:

- Verified Wireshark installation.
- Selected an active network interface.
- Captured live network traffic.
- Applied TCP display filters.
- Inspected Ethernet II headers.
- Examined IPv4 source and destination addresses.
- Identified TCP ports and flags.
- Observed SYN and SYN-ACK packets.
- Used Follow TCP Stream to inspect communication.
- Observed encrypted HTTPS stream content.

### Useful Wireshark Filters

All TCP traffic:

```wireshark
tcp
```

Initial SYN packets:

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

SYN-ACK packets:

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

Traffic involving a specific IP:

```wireshark
ip.addr == 192.168.1.10
```

Traffic from a specific source:

```wireshark
ip.src == 192.168.1.10
```

Traffic to a specific destination:

```wireshark
ip.dst == 192.168.1.10
```

### Important Practical Observation

When inspecting an HTTPS TCP stream, application content may appear unreadable because TLS encrypts the communication.

This demonstrates the importance of understanding encryption when investigating network traffic.

---

## 9. SOC Analyst Security Relevance

Networking knowledge supports several defensive investigation activities.

| Security Scenario | Networking Knowledge Required |
|---|---|
| SYN Flood Investigation | TCP handshake and flags |
| Port Scan Investigation | TCP connection patterns and ports |
| Suspicious External Connection | Source and destination IP addresses |
| Internal Network Investigation | Private IP ranges and subnetting |
| Device Identification | MAC addresses |
| Packet Troubleshooting | TTL and network layers |
| Encrypted Traffic Investigation | TCP, TLS, and connection metadata |
| Network Segmentation | Subnetting and routing |

### Example SOC Investigation

**Scenario:** An analyst observes repeated TCP SYN packets from one source to many destination ports.

Possible investigation steps:

1. Identify the source IP.
2. Identify destination IP addresses and ports.
3. Examine TCP flags.
4. Determine whether connections are established.
5. Check whether the activity resembles port scanning.
6. Correlate findings with firewall or endpoint logs.

A single indicator should not automatically be treated as proof of malicious activity. Analysts investigate context and supporting evidence.

---

## 10. Key Learning Outcomes

After completing this week, I can:

- Explain network communication fundamentals.
- Describe the OSI and TCP/IP models.
- Identify common protocols and their network layers.
- Explain encapsulation and decapsulation.
- Differentiate TCP and UDP.
- Describe TCP connection establishment and termination.
- Recognize common TCP flags.
- Identify IPv4 private and special-purpose ranges.
- Calculate basic IPv4 subnets.
- Explain IPv6 addressing fundamentals.
- Understand MAC addresses and OUI.
- Differentiate hubs, switches, and routers.
- Explain TTL and hop-based packet forwarding.
- Apply basic Wireshark filters.
- Inspect basic packet headers and connection metadata.

---

## 11. Week Completion Status

**Module:** Week 01 — Networking Fundamentals

**Learning status:** Core networking theory and associated exercises completed.

**Practical tools:** Wireshark and Windows Command Prompt.

**Next module:** Week 02 — Networking II.

Week 02 will cover DNS, HTTP/HTTPS, DHCP, ARP, ICMP, NAT/PAT, firewalls, IDS/IPS, common network ports, and further network traffic analysis.

---

## 12. Repository Structure

```text
Week-01-Networking-Fundamentals/
│
├── README.md
│
├── Notes/
│   ├── 01-Networking-Basics.md
│   ├── 02-OSI-and-TCP-IP-Models.md
│   ├── 03-TCP-UDP-and-Handshake.md
│   ├── 04-IPv4-and-Subnetting.md
│   ├── 05-IPv6-and-MAC-Addressing.md
│   └── 06-Network-Devices-and-TTL.md
│
├── Diagrams/
│
├── Practical-Labs/
│   ├── Wireshark-TCP-Analysis.md
│   └── Screenshots/
│
└── Quiz/
    └── Week-01-Assessment.md
```

---

*This documentation is part of my ongoing SOC Analyst learning journey, focused on developing practical networking and defensive security skills.*
