# DHCP Analysis – Practical Lab

## 1. Lab Overview

**Topic:** Dynamic Host Configuration Protocol (DHCP)  
**Category:** Networking Fundamentals – Week 02

**Tools Used:**
- Windows Command Prompt
- Wireshark
- Windows Network Configuration

## 2. Objective

The objective of this lab was to understand how DHCP automatically assigns network configuration to client devices and to analyze the DHCP DORA process using Wireshark.

## 3. DHCP Fundamentals

DHCP stands for Dynamic Host Configuration Protocol.

It automatically provides network configuration to devices, including:

- IP address
- Subnet mask
- Default gateway
- DNS server
- IP lease duration

DHCP uses:

- UDP port 67 – DHCP Server
- UDP port 68 – DHCP Client

## 4. DHCP DORA Process

DHCP uses a four-step process called DORA.

| Step | Message | Purpose |
|---|---|---|
| 1 | Discover | Client searches for a DHCP server |
| 2 | Offer | Server offers an IP address |
| 3 | Request | Client requests the offered IP |
| 4 | Acknowledge | Server confirms the assignment |

## 5. Practical Lab 1 – Windows IP Configuration

### 5.1 View Network Configuration

**Command:**

```cmd
ipconfig /all
```

**Purpose:** Displays detailed network configuration, including IP address, subnet mask, gateway, DNS, and DHCP status.

### 5.2 Release IP Address

**Command:**

```cmd
ipconfig /release
```

**Purpose:** Releases the current DHCP-assigned IPv4 address.

### 5.3 Renew IP Address

**Command:**

```cmd
ipconfig /renew
```

**Purpose:** Requests network configuration from a DHCP server.

### 5.4 Observed Network Configuration

The following configuration was observed on the Windows Wi-Fi adapter:

| Parameter | Observed Value |
|---|---|
| Network Adapter | Realtek RTL8188FTV Wireless LAN USB 2.0 |
| IPv4 Address | 192.168.100.22 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.100.1 |
| DHCP Server | 192.168.100.1 |
| DNS Server | 192.168.100.1 |
| DHCP Enabled | Yes |

The IP address was successfully renewed using `ipconfig /renew`.

## 6. Practical Lab 2 – DHCP Packet Analysis

### 6.1 Wireshark Display Filter

```text
dhcp
```

### 6.2 Observed DORA Communication

The following DHCP messages were captured:

| Step | Frame | Source IP | Destination IP | Message |
|---|---:|---|---|---|
| Discover | 358 | 0.0.0.0 | 255.255.255.255 | DHCP Discover |
| Offer | 404 | 192.168.100.1 | 192.168.100.22 | DHCP Offer |
| Request | 405 | 0.0.0.0 | 255.255.255.255 | DHCP Request |
| ACK | 407 | 192.168.100.1 | 192.168.100.22 | DHCP ACK |

**Transaction ID:** `0xa7b5c636`

All four messages used the same transaction ID, helping identify them as part of the same DHCP exchange.

### 6.3 Packet Analysis

- The client initially sent a broadcast DHCP Discover message.
- The DHCP server responded with an Offer.
- The client broadcast a DHCP Request.
- The server confirmed the configuration through DHCP ACK.

This demonstrated the complete DORA process in a real packet capture.

## 7. Important DHCP Concepts

### DHCP Lease

A lease is the period for which a DHCP server assigns an IP address to a client.

### APIPA

Automatic Private IP Addressing (APIPA) uses the address range:

`169.254.0.0/16`

A device may assign itself an APIPA address when it cannot obtain an IPv4 address from a DHCP server.

An APIPA address can indicate a DHCP or network connectivity problem.

## 8. SOC Analyst Relevance

DHCP monitoring helps SOC Analysts investigate:

- Unexpected devices joining a network.
- Unauthorized DHCP servers.
- Suspicious IP address assignments.
- DHCP starvation attacks.
- Abnormal DHCP request patterns.
- Devices receiving unexpected network configurations.

DHCP logs can help correlate a device's IP address with its MAC address and lease information.

## 9. Key Learning Points

1. DHCP automatically assigns network configuration.
2. DHCP uses UDP ports 67 and 68.
3. DORA means Discover, Offer, Request, and Acknowledge.
4. A DHCP lease is temporary.
5. APIPA addresses belong to the `169.254.0.0/16` range.
6. Wireshark can identify DHCP messages using the `dhcp` filter.
7. Transaction IDs help correlate DHCP communication.

## 10. Conclusion

This practical lab provided hands-on experience with Windows DHCP commands and packet-level DHCP analysis.

The complete DORA process was successfully observed in Wireshark, including the Discover, Offer, Request, and ACK messages.

These skills are useful for SOC Analysts investigating network configuration problems and suspicious DHCP activity.
