# ARP Analysis – Practical Lab

## 1. Lab Overview

**Topic:** Address Resolution Protocol (ARP)  
**Category:** Networking Fundamentals – Week 02

**Tools Used:**
- Windows Command Prompt
- Wireshark
- Windows ARP utility
- Local Wi-Fi network

## 2. Objectives

- Understand how ARP resolves IPv4 addresses into MAC addresses.
- Inspect the ARP cache.
- Capture ARP requests and replies.
- Identify source and destination MAC addresses.
- Understand ARP spoofing from a SOC Analyst perspective.

## 3. ARP Fundamentals

ARP stands for Address Resolution Protocol.

It is used in IPv4 local networks to discover the MAC address associated with a known IPv4 address.

For example, when a device wants to communicate with its local gateway, it may use ARP to discover the gateway's MAC address.

**Important:** ARP operates within the local network and is not used to resolve remote public IP addresses directly.

## 4. Practical Lab 1 – Inspect ARP Cache

### Command

```cmd
arp -a
```

**Purpose:** Displays the ARP cache, which contains IP-to-MAC address mappings.

### Observed Results

The Windows system displayed the following entries:

| IPv4 Address | MAC Address | Type |
|---|---|---|
| 192.168.100.1 | 88-3f-d4-f2-db-0a | Dynamic |
| 224.0.0.22 | 01-00-5e-00-00-16 | Static |

The default gateway was associated with a dynamic MAC address entry.

## 5. Practical Lab 2 – Clear ARP Cache

### Command

Run Command Prompt as Administrator:

```cmd
arp -d *
```

**Purpose:** Deletes ARP cache entries so that address resolution can be observed again.

After clearing the cache, the gateway was contacted to trigger a new ARP resolution.

## 6. Practical Lab 3 – Test Gateway Connectivity

### Command

```cmd
ping 192.168.100.1
```

**Observed Result:**
- Four echo requests were sent.
- Four replies were received.
- Packet loss: 0%.
- Average response time: approximately 7 ms.

This confirmed that the gateway responded to ICMP echo requests during the test.

## 7. Practical Lab 4 – Wireshark ARP Analysis

### 7.1 Capture Setup

1. Open Wireshark.
2. Select the active Wi-Fi interface.
3. Start packet capture.
4. Apply the following display filter:

```text
arp
```

5. Clear the ARP cache.
6. Ping the default gateway.

### 7.2 Observed ARP Request

**Frame:** 996

| Field | Observed Value |
|---|---|
| Message | ARP Request |
| Sender IP | 192.168.100.22 |
| Target IP | 192.168.100.1 |
| Operation | Request |

The request asked:

"Who has 192.168.100.1? Tell 192.168.100.22."

The request was broadcast on the local network.

### 7.3 Observed ARP Reply

**Frame:** 997

| Field | Observed Value |
|---|---|
| Message | ARP Reply |
| Sender IP | 192.168.100.1 |
| Sender MAC | 88:3f:d4:f2:db:0a |
| Target IP | 192.168.100.22 |
| Target MAC | 00:e0:24:91:bc:88 |
| Opcode | Reply (2) |

The gateway replied with its MAC address.

### 7.4 Packet Analysis

The ARP exchange demonstrated the following process:

1. The Windows client needed the MAC address of its default gateway.
2. It broadcast an ARP request asking which device owned `192.168.100.1`.
3. The gateway replied with its MAC address.
4. The client could then use the resolved MAC address for local Ethernet communication.

## 8. ARP Request vs ARP Reply

| Feature | ARP Request | ARP Reply |
|---|---|---|
| Purpose | Asks for a MAC address | Provides a MAC address |
| Typical Destination | Broadcast MAC | Requesting device MAC |
| Opcode | 1 | 2 |
| Information | Who has this IP? | This IP is at this MAC |

## 9. ARP Spoofing and Security

ARP spoofing is an attack in which an attacker sends forged ARP messages to associate an incorrect MAC address with an IP address.

It may be used to perform a Man-in-the-Middle (MITM) attack.

### Possible Warning Signs

- Unexpected changes in ARP cache entries.
- Multiple MAC addresses claiming the same IP address.
- Unexpected gateway MAC address changes.
- Unusual ARP reply patterns.

These indicators require investigation because legitimate network changes can also cause ARP entries to change.

## 10. SOC Analyst Relevance

ARP analysis helps SOC Analysts investigate:

- Potential ARP spoofing.
- Possible Man-in-the-Middle attacks.
- Unexpected IP-to-MAC mappings.
- Suspicious local network activity.
- Devices impersonating the default gateway.

Analysts should compare ARP observations with trusted network inventory and gateway information.

## 11. Key Learning Points

1. ARP resolves IPv4 addresses into MAC addresses on a local network.
2. `arp -a` displays the ARP cache.
3. `arp -d *` clears ARP cache entries.
4. ARP Request uses opcode 1.
5. ARP Reply uses opcode 2.
6. ARP requests are normally broadcast.
7. ARP spoofing can enable Man-in-the-Middle attacks.
8. Unexpected IP-to-MAC changes should be investigated.

## 12. Conclusion

This practical lab demonstrated how ARP resolves local IPv4 addresses into MAC addresses.

The ARP cache was inspected and cleared, and Wireshark captured a complete ARP request and reply between the Windows client and its default gateway.

These skills help SOC Analysts investigate suspicious local network activity and possible ARP spoofing attacks.
