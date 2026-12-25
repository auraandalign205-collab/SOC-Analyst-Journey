# Practical Lab 01: Wireshark TCP Traffic Analysis

## 1. Lab Overview

| Field | Details |
|---|---|
| Lab Name | Wireshark TCP Traffic Analysis |
| Week | Week 01 – Networking Fundamentals |
| Tool | Wireshark |
| Operating System | Windows |
| Network Interface | Wi-Fi |
| Protocols Analysed | Ethernet II, IPv4, TCP, TLS |
| Difficulty | Beginner |
| Learning Area | Network Traffic Analysis |

### Objective

The purpose of this practical lab is to understand how TCP communication appears in real network traffic and how a SOC Analyst can inspect packets using Wireshark.

By completing this lab, I aimed to:

- Capture live network traffic.
- Identify TCP packets.
- Understand source and destination IP addresses.
- Identify source and destination port numbers.
- Inspect Ethernet II and IPv4 headers.
- Understand TCP flags such as SYN, SYN-ACK, FIN and ACK.
- Observe the Time To Live (TTL) field.
- Understand why HTTPS application data is encrypted.

---

## 2. Lab Environment and Preparation

### Tool Used: Wireshark

Wireshark is a network protocol analyser used to capture and inspect network packets.

It helps security analysts understand communication between devices and investigate suspicious network activity.

### Preparation

1. Open Wireshark.
2. Select the active Wi-Fi network interface.
3. Start packet capture.
4. Generate normal network traffic by browsing websites.
5. Stop the capture after collecting packets.
6. Apply display filters to identify TCP traffic.

**Important:** Packet capture should only be performed on networks and devices that you are authorised to monitor.

---

## 3. Understanding the TCP Filter

The following display filter was used:

```text
tcp
```

This filter displays TCP packets captured by Wireshark.

### TCP SYN Filter

```text
tcp.flags.syn == 1
```

This filter displays TCP packets with the SYN flag enabled.

### TCP SYN-ACK Filter

```text
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

This filter helps identify packets with both SYN and ACK flags enabled.

### TCP FIN Filter

```text
tcp.flags.fin == 1
```

This filter identifies TCP packets with the FIN flag enabled.

### Why Filters Are Important

A real network capture can contain thousands of packets. Display filters help analysts focus on specific protocols, connections and suspicious activity.

---

## 4. Packet Analysis

During the practical session, I inspected different TCP packets and examined their protocol headers.

### 4.1 Ethernet II Header

Ethernet II is the data-link layer framing format used in Ethernet networks.

The captured packet showed:

| Field | Observed Value |
|---|---|
| Source MAC Address | `88:3f:d4:f2:db:0a` |
| Destination MAC Address | `00:e0:24:91:bc:88` |
| Ethernet Type | IPv4 (`0x0800`) |

**Analysis:**

- Source MAC identifies the sender's network interface at the local Ethernet frame level.
- Destination MAC identifies the next local network destination.
- Ethernet Type `0x0800` indicates that the frame carries an IPv4 packet.

A MAC address operates at the Data Link Layer (OSI Layer 2).

### 4.2 IPv4 Header

The packet's IPv4 header contained:

| Field | Observed Value |
|---|---|
| Source IP | `23.52.40.123` |
| Destination IP | `192.168.100.22` |
| TTL | `51` |
| Protocol | TCP |

**Analysis:**

- The source IP identifies the remote endpoint in this packet.
- The destination IP identifies the local device.
- TTL indicates the remaining hop limit for the IPv4 packet.
- The Protocol field identifies TCP as the transport-layer protocol.

The TTL value decreases when a packet passes through a router.

### 4.3 TCP Header

One inspected TCP packet contained:

| Field | Observed Value |
|---|---|
| Source Port | `443` |
| Destination Port | `50456` |
| Flags | FIN, ACK |

**Analysis:**

- Port `443` is commonly used by HTTPS services.
- Port `50456` is an example of a client-side ephemeral port.
- FIN indicates that a TCP endpoint is requesting to close its sending direction.
- ACK acknowledges received TCP data or control information.

This packet demonstrated TCP connection-closing behaviour.

---

## 5. TCP Three-Way Handshake Observation

A TCP connection normally begins with a three-way handshake.

The three stages are:

| Stage | TCP Flags | Purpose |
|---|---|---|
| 1 | SYN | Client requests a connection |
| 2 | SYN-ACK | Server acknowledges and responds |
| 3 | ACK | Client acknowledges the response |

### Captured Observation

A TCP SYN packet was observed:

| Field | Value |
|---|---|
| Source IP | `192.168.100.22` |
| Destination IP | `142.250.202.46` |
| Source Port | `50470` |
| Destination Port | `443` |
| TTL | `128` |
| TCP Flag | SYN |

A SYN-ACK packet was also observed in the reverse direction.

**Important Finding:**

Although a SYN packet and a SYN-ACK packet were observed, the matching final ACK was not verified in the captured stream.

Therefore, this practical confirms observation of TCP connection-establishment packets, but does not claim that the complete three-way handshake was successfully verified.

---

## 6. Understanding HTTPS Encryption

During the practical, I used Wireshark's Follow TCP Stream feature to inspect application communication.

The displayed content was not readable as normal text.

### Why Was the Data Unreadable?

The communication used HTTPS, which protects application data through encryption using TLS (Transport Layer Security).

Wireshark can still display useful metadata, including:

- Source and destination IP addresses.
- Source and destination ports.
- TCP flags.
- Packet lengths.
- Timing information.
- TLS protocol information when available.

However, encrypted application data cannot normally be read as plain text without the appropriate decryption keys and session information.

**SOC Relevance:** Encrypted traffic is common in modern networks. Analysts can still investigate connection metadata, unusual destinations, communication patterns and other indicators without automatically being able to read the encrypted content.

---

## 7. Practical Commands and Filters

The following commands and filters are useful during network troubleshooting and security analysis.

| Command / Filter | Purpose |
|---|---|
| `ipconfig` | Displays Windows IP configuration |
| `ipconfig /all` | Displays detailed network configuration |
| `ping 8.8.8.8` | Tests connectivity to an IP address |
| `netstat -ano` | Displays network connections and process IDs |
| `tracert 8.8.8.8` | Displays the route towards a destination |
| `tcp` | Displays TCP packets |
| `tcp.port == 443` | Displays traffic using TCP port 443 |
| `tcp.flags.syn == 1` | Displays TCP SYN packets |
| `tcp.flags.fin == 1` | Displays TCP FIN packets |
| `ip.addr == 192.168.100.22` | Displays packets involving a specific IP |
| `tcp.stream == 91` | Filters packets belonging to TCP stream 91 |

**Note:** Windows commands are entered in Command Prompt or PowerShell. Wireshark display filters are entered in Wireshark's display-filter bar.

---

## 8. SOC Analyst Perspective

Network traffic analysis is an important responsibility of a Security Operations Center (SOC) Analyst.

This practical introduced several useful investigation skills.

### What a SOC Analyst Can Investigate

1. **Unexpected Connections:** Identify communication with unfamiliar external IP addresses.
2. **Unusual Ports:** Investigate connections using unexpected or suspicious ports.
3. **TCP SYN Activity:** Identify unusual connection attempts that may require further investigation.
4. **Connection Termination:** Examine FIN and RST packets when troubleshooting abnormal connections.
5. **Encrypted Traffic:** Analyse TLS connection metadata and communication patterns.
6. **Network Behaviour:** Identify unusual communication between internal and external systems.

### Example Security Scenario

Suppose an employee's computer repeatedly attempts to connect to an unfamiliar external server.

A SOC Analyst may investigate:

- Which internal device initiated the connection?
- What is the destination IP address?
- Which destination port was used?
- How frequently did the connection occur?
- Was the connection successful?
- Is the destination associated with suspicious activity?

Wireshark can provide useful packet-level evidence for this investigation.

---

## 9. Lab Results and Observations

| Test | Result |
|---|---|
| Wireshark installed and opened | Completed |
| Wi-Fi packet capture | Completed |
| TCP packet identification | Completed |
| Ethernet II header inspection | Completed |
| IPv4 header inspection | Completed |
| TCP source and destination port inspection | Completed |
| TCP FIN and ACK flags identified | Completed |
| TCP SYN packet observed | Completed |
| TCP SYN-ACK packet observed | Completed |
| Matching final handshake ACK verified | Not verified |
| HTTPS encrypted content observed | Completed |

### Key Learning Outcomes

After completing this practical, I learned how to:

- Capture real network traffic using Wireshark.
- Apply display filters to investigate TCP communication.
- Read Ethernet II, IPv4 and TCP headers.
- Identify IP addresses and port numbers.
- Recognise TCP control flags.
- Understand the purpose of the TCP three-way handshake.
- Understand why HTTPS traffic is not normally readable as plain text.
- Relate packet analysis to real SOC investigations.

---

## 10. Evidence and Screenshots

Add your actual practical screenshots in the `Screenshots` folder.

Suggested evidence:

| Screenshot | Description |
|---|---|
| `01-wireshark-capture.png` | Wi-Fi packet capture in Wireshark |
| `02-tcp-filter.png` | TCP display filter applied |
| `03-ethernet-ipv4-header.png` | Ethernet II and IPv4 header inspection |
| `04-tcp-header.png` | TCP ports and flags |
| `05-tcp-syn.png` | Observed TCP SYN packet |
| `06-tcp-syn-ack.png` | Observed TCP SYN-ACK packet |
| `07-https-stream.png` | Follow TCP Stream showing encrypted content |

*Screenshots should only be added after they have actually been captured. Do not use sample screenshots as proof of completed work.*

---

## 11. Conclusion

This practical provided hands-on experience with Wireshark and TCP traffic analysis.

I learned how network packets contain multiple protocol headers and how these headers help identify communication between devices.

I also observed TCP control flags, examined IP addresses and ports, and understood why HTTPS application data is encrypted.

These skills form an important foundation for future SOC Analyst tasks, including network monitoring, traffic investigation and security incident analysis.

---

**Learning Track:** SOC Analyst Journey  
**Module:** Week 01 – Networking Fundamentals  
**Practical:** Wireshark TCP Traffic Analysis  
**Status:** Practical completed; matching final TCP handshake ACK not verified.
