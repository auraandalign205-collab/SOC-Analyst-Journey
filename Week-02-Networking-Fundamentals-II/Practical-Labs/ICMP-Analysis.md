# ICMP Analysis – Practical Lab

## 1. Lab Overview

**Topic:** Internet Control Message Protocol (ICMP)  
**Category:** Networking Fundamentals – Week 02

**Tools Used:**
- Windows Command Prompt
- Wireshark
- Windows `ping` utility
- Windows `tracert` utility

## 2. Objectives

- Understand the purpose of ICMP.
- Perform connectivity tests using ping.
- Trace network routes using tracert.
- Analyze ICMP Echo Requests and Replies in Wireshark.
- Understand common ICMP message types and their SOC relevance.

## 3. ICMP Fundamentals

ICMP stands for Internet Control Message Protocol.

It is used by network devices to report errors and provide diagnostic information about IP communication.

**Important facts:**
- ICMP is part of the IP networking suite.
- ICMP for IPv4 uses protocol number **1**.
- ICMP does not use TCP or UDP ports.
- Ping uses ICMP Echo Request and Echo Reply messages.

## 4. Important ICMP Message Types

| Type | Message | Purpose |
|---|---|---|
| 0 | Echo Reply | Responds to an Echo Request |
| 3 | Destination Unreachable | Indicates that a destination or service is unreachable |
| 8 | Echo Request | Requests a connectivity response |
| 11 | Time Exceeded | Indicates that a packet's TTL expired |

## 5. Practical Lab 1 – Ping Public IP Address

### Command

```cmd
ping 8.8.8.8
```

**Purpose:** Tests network connectivity using ICMP Echo Requests.

### Observed Results

- Destination: `8.8.8.8`
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: approximately 40 ms
- Observed TTL: 114

**Analysis:** The destination responded to all four ICMP Echo Requests during the test.

## 6. Practical Lab 2 – Trace Network Route

### Command

```cmd
tracert 8.8.8.8
```

**Purpose:** Identifies the network hops between the local device and a destination.

### Observed Results

- Destination: `8.8.8.8`
- Total hops observed: 12
- First hop: `192.168.100.1`
- Final destination: `dns.google [8.8.8.8]`

One probe displayed an asterisk (`*`) at an intermediate hop, while the other probes received responses.

**Analysis:** An asterisk indicates that a particular probe did not receive a response within the timeout period. It does not automatically mean that the router or hop is offline.

## 7. Practical Lab 3 – Ping Default Gateway

### Command

```cmd
ping -n 4 192.168.100.1
```

**Purpose:** Tests connectivity between the Windows client and its default gateway.

**Command Explanation:**

- `ping` sends ICMP Echo Requests.
- `-n 4` specifies four requests in Windows.
- `192.168.100.1` is the default gateway.

### Observed Results

| Parameter | Result |
|---|---|
| Destination | 192.168.100.1 |
| Packets Sent | 4 |
| Packets Received | 4 |
| Packet Loss | 0% |
| Minimum Time | 7 ms |
| Maximum Time | 10 ms |
| Average Time | 8 ms |
| TTL | 64 |

**Analysis:** The gateway successfully responded to all four ICMP requests.

## 8. Practical Lab 4 – Wireshark ICMP Analysis

### 8.1 Display Filter

```text
icmp
```

### 8.2 Observed Packets

Wireshark displayed eight ICMP packets:

- Four Echo Requests.
- Four Echo Replies.

### 8.3 Echo Request Analysis

**Frame:** 265

| Field | Value |
|---|---|
| Source IP | 192.168.100.22 |
| Destination IP | 192.168.100.1 |
| ICMP Type | 8 |
| Message | Echo Request |
| TTL | 128 |

The Windows client sent an Echo Request to the default gateway.

### 8.4 Echo Reply Analysis

**Frame:** 266

| Field | Value |
|---|---|
| Source IP | 192.168.100.1 |
| Destination IP | 192.168.100.22 |
| ICMP Type | 0 |
| Message | Echo Reply |
| TTL | 64 |

The gateway responded to the client's Echo Request.

### 8.5 Packet Analysis

The capture demonstrated:

1. The client sent an ICMP Echo Request.
2. The gateway received the request.
3. The gateway returned an ICMP Echo Reply.
4. The client received the response.

This confirmed successful ICMP communication between the two devices.

## 9. TTL – Time To Live

TTL is an IPv4 header field that limits how many router hops a packet can pass through.

Each router normally decreases the TTL by one.

When the TTL reaches zero, the packet is discarded and the router normally sends an ICMP Time Exceeded message.

TTL is useful for:
- Preventing packets from circulating indefinitely.
- Understanding network paths.
- Diagnosing routing problems.

## 10. Important ICMP Diagnostic Results

| Result | Meaning |
|---|---|
| Reply received | Destination responded to the Echo Request |
| Request timed out | No response arrived before the timeout |
| Destination Host Unreachable | A device reports that the host cannot be reached |
| Time Exceeded | Packet TTL expired |

**Important:** A failed ping does not always mean a destination is offline. A firewall may block ICMP while other services remain accessible.

## 11. SOC Analyst Relevance

ICMP monitoring helps SOC Analysts investigate:

- Network connectivity problems.
- Network reconnaissance.
- Ping sweeps.
- Unusual ICMP traffic patterns.
- Possible ICMP tunneling.
- Suspicious ICMP communication between internal and external devices.

ICMP activity should be correlated with other network and endpoint evidence before classifying it as malicious.

## 12. Key Learning Points

1. ICMP provides network error reporting and diagnostic information.
2. IPv4 ICMP protocol number is 1.
3. Echo Request uses Type 8.
4. Echo Reply uses Type 0.
5. Destination Unreachable uses Type 3.
6. Time Exceeded uses Type 11.
7. Ping tests connectivity using ICMP.
8. Tracert helps identify network hops.
9. TTL decreases as packets pass through routers.
10. A failed ping does not automatically prove that a host is offline.

## 13. Conclusion

This practical lab provided hands-on experience with ICMP connectivity testing, route tracing, and packet analysis.

Ping and tracert were used to examine network connectivity, while Wireshark captured Echo Requests and Echo Replies between the Windows client and its gateway.

These skills are useful for SOC Analysts investigating network communication and suspicious ICMP activity.
