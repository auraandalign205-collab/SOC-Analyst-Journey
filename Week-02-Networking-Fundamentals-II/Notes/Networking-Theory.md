# Week 02 – Networking Fundamentals II

## 1. Domain Name System (DNS)

DNS translates human-readable domain names into IP addresses so devices can communicate over networks.

### Common DNS Records

| Record | Purpose |
|---|---|
| A | Maps a domain to an IPv4 address |
| AAAA | Maps a domain to an IPv6 address |
| MX | Identifies mail servers |
| TXT | Stores text information, often used for SPF and verification |
| PTR | Maps an IP address to a domain name |
| NS | Identifies authoritative name servers |
| SOA | Contains administrative information about a DNS zone |

### Important Concepts

- **Recursive Resolver:** Finds the answer on behalf of a client.
- **Authoritative DNS Server:** Provides authoritative DNS records for a domain.
- **DNS Cache:** Stores previous DNS responses temporarily.
- **TTL:** Defines how long a DNS record can remain cached.

### SOC Relevance

Unusual DNS queries, suspicious domains, and unexpected DNS traffic may indicate malware communication, phishing, or command-and-control activity.

---

## 2. HTTP and HTTPS

HTTP is an application-layer protocol used for communication between web clients and servers.

HTTPS is HTTP protected by TLS encryption.

### Common Ports

| Protocol | Default Port |
|---|---:|
| HTTP | 80 |
| HTTPS | 443 |

### Common HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieves information |
| POST | Submits information |
| PUT | Replaces a resource |
| PATCH | Updates part of a resource |
| DELETE | Removes a resource |

### Common HTTP Status Codes

| Status | Meaning |
|---|---|
| 200 | OK |
| 301 | Moved Permanently |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

### TLS Handshake

1. Client sends a Client Hello.
2. Server responds with a Server Hello.
3. Both sides establish the required cryptographic parameters.
4. Secure communication begins.

HTTPS encrypts application data, making its contents unreadable in a basic packet capture without the required decryption keys.

### SOC Relevance

Analysts examine HTTP requests, response codes, domains, TLS metadata, and unusual communication patterns to identify suspicious web activity.

---

## 3. Dynamic Host Configuration Protocol (DHCP)

DHCP automatically provides network configuration to devices.

It can assign:

- IP address
- Subnet mask
- Default gateway
- DNS server

### DHCP DORA Process

| Step | Message | Purpose |
|---|---|---|
| 1 | Discover | Client searches for a DHCP server |
| 2 | Offer | Server offers an IP configuration |
| 3 | Request | Client requests the offered configuration |
| 4 | ACK | Server confirms the assignment |

### Common Ports

- DHCP Server: UDP 67
- DHCP Client: UDP 68

### APIPA

Automatic Private IP Addressing uses the range:

`169.254.0.0/16`

A device may assign itself an APIPA address when it cannot obtain an IPv4 configuration from DHCP.

### SOC Relevance

Unexpected DHCP servers, unusual IP assignments, and repeated DHCP failures can indicate network misconfiguration or suspicious activity.

---

## 4. Network Address Translation (NAT)

NAT translates IP addresses, commonly allowing private network devices to communicate with external networks.

### Private IPv4 Ranges

| Range | Address Space |
|---|---|
| 10.0.0.0/8 | 10.0.0.0 – 10.255.255.255 |
| 172.16.0.0/12 | 172.16.0.0 – 172.31.255.255 |
| 192.168.0.0/16 | 192.168.0.0 – 192.168.255.255 |

### Types of NAT

- **Static NAT:** Maps one private IP to one public IP.
- **Dynamic NAT:** Maps private IPs to available public IPs from a pool.
- **PAT:** Allows multiple devices to share a public IP by using different port numbers.

### SOC Relevance

NAT logs can help analysts correlate internal devices with external connections. Source ports and timestamps are important during investigations.

---

## 5. Firewall

A firewall monitors and controls incoming and outgoing network traffic according to security rules.

### Traffic Directions

- **Inbound:** Traffic entering a device or network.
- **Outbound:** Traffic leaving a device or network.

### Firewall Actions

- Allow: Permits traffic.
- Block: Denies traffic.
- Log: Records traffic activity.

### Stateful vs Stateless Firewall

| Stateful | Stateless |
|---|---|
| Tracks connection state | Evaluates packets independently |
| Understands established sessions | Does not maintain session context |
| Makes decisions using connection information | Uses configured packet rules |

### Windows Firewall Profiles

- Domain
- Private
- Public

### SOC Relevance

Firewall logs help analysts identify blocked connections, unauthorized access attempts, unusual outbound traffic, and policy violations.

---

## 6. Intrusion Detection System (IDS) and Intrusion Prevention System (IPS)

Both technologies help identify suspicious or malicious network activity.

### IDS

An Intrusion Detection System monitors activity and generates alerts when suspicious behavior is detected.

### IPS

An Intrusion Prevention System can detect and actively block suspicious traffic, commonly by operating inline.

| IDS | IPS |
|---|---|
| Detects suspicious activity | Detects and can prevent suspicious activity |
| Generates alerts | Can block traffic |
| Usually monitors traffic | Commonly operates inline |

### Detection Outcomes

- **True Positive:** Malicious activity correctly detected.
- **False Positive:** Normal activity incorrectly flagged.
- **True Negative:** Normal activity correctly identified.
- **False Negative:** Malicious activity is missed.

### Snort

Snort is an open-source network intrusion detection and prevention tool.

### SOC Relevance

Analysts investigate IDS/IPS alerts, validate suspicious activity, and distinguish genuine threats from false positives.

---

## 7. Proxy Server

A proxy server acts as an intermediary between a client and another server.

### Types of Proxy

**Forward Proxy**
- Receives requests from clients.
- Communicates with external servers on their behalf.
- Can support filtering and access control.

**Reverse Proxy**
- Receives requests from external clients.
- Forwards requests to backend servers.
- Can provide load balancing and hide backend infrastructure.

**Transparent Proxy**
- Can intercept and process traffic without requiring users to configure a conventional proxy manually.

### SOC Relevance

Proxy logs may contain:

- Username
- Source IP address
- Destination domain or IP
- Timestamp
- HTTP method
- Response status
- Allow or block action

Analysts use these logs to investigate suspicious web access and policy violations.

---

## 8. Virtual Private Network (VPN)

A VPN creates a protected communication tunnel between a device or network and a VPN endpoint.

### Main Security Features

- Encryption
- Authentication
- Tunneling
- Protected communication over untrusted networks

### Common VPN Types

- **Remote Access VPN:** Connects an individual device to a private network.
- **Site-to-Site VPN:** Connects two or more networks.
- **SSL VPN:** Uses TLS-based technologies for protected remote access.

### Common VPN Protocols and Ports

| Protocol | Common Port |
|---|---|
| OpenVPN | UDP/TCP 1194 |
| WireGuard | UDP 51820 |
| IKEv2/IPsec | UDP 500 and 4500 |
| L2TP | UDP 1701; IPsec commonly also uses UDP 500 and 4500 |

### SOC Relevance

VPN logs can help analysts investigate unusual login attempts, unexpected access locations, authentication failures, and suspicious connection durations.

---

## 9. Nmap – Network Scanning

Nmap is a network discovery and security auditing tool used to identify hosts, open ports, services, and potential exposure.

### Common Nmap Commands

| Command | Purpose |
|---|---|
| `nmap -sn 192.168.56.0/24` | Host discovery without a port scan |
| `nmap 192.168.56.100` | Scans common TCP ports |
| `nmap -sV 192.168.56.100` | Attempts service/version detection |
| `nmap -O 192.168.56.100` | Attempts OS detection |
| `nmap -p 22,80,443 192.168.56.100` | Scans selected ports |
| `nmap -sS 192.168.56.100` | TCP SYN scan |
| `nmap -sU 192.168.56.100` | UDP scan |
| `nmap -p- 192.168.56.100` | Scans all TCP ports |

### Common Port States

- **Open:** A service is accepting connections.
- **Closed:** The host responds, but no service is listening on that port.
- **Filtered:** Nmap cannot determine whether the port is open because filtering prevents a clear response.
- **Unfiltered:** The port is accessible to the scan, but its open/closed state is not determined by that scan type.

### SOC Relevance

Nmap can help identify exposed services and unexpected open ports. Scanning should only be performed on systems for which authorization has been granted.

---

## 10. Address Resolution Protocol (ARP)

ARP maps an IPv4 address to a MAC address within a local network.

### ARP Process

1. A device checks its ARP cache.
2. If the mapping is missing, it broadcasts an ARP Request.
3. The device with the matching IP sends an ARP Reply.
4. The sender stores the IP-to-MAC mapping in its ARP cache.

### ARP Operations

| Operation | Opcode |
|---|---:|
| ARP Request | 1 |
| ARP Reply | 2 |

### ARP Spoofing

ARP spoofing occurs when an attacker sends forged ARP messages to associate an incorrect MAC address with an IP address.

It may enable a Man-in-the-Middle (MITM) attack.

### SOC Relevance

Analysts can inspect ARP traffic for unexpected IP-to-MAC changes, suspicious duplicate claims, and possible ARP spoofing.

---

## 11. Internet Control Message Protocol (ICMP)

ICMP is used by network devices to send error messages and diagnostic information.

ICMP for IPv4 uses IP protocol number 1. It does not use TCP or UDP port numbers.

### Common ICMP Types

| Type | Message | Purpose |
|---:|---|---|
| 0 | Echo Reply | Responds to an Echo Request |
| 3 | Destination Unreachable | Reports that a destination or service cannot be reached |
| 8 | Echo Request | Requests a connectivity response |
| 11 | Time Exceeded | Reports that a packet's TTL has expired |

### Ping

The `ping` command uses ICMP Echo Requests and Echo Replies to test connectivity.

Example:

`ping 8.8.8.8`

A successful response confirms that an ICMP reply was received. It does not prove that every service or port on the destination is accessible.

### TTL and Traceroute

TTL (Time To Live) decreases as an IPv4 packet passes through routers.

When TTL reaches zero, the router normally discards the packet and sends an ICMP Time Exceeded message.

Windows:

`tracert 8.8.8.8`

Linux:

`traceroute 8.8.8.8`

Windows `tracert` commonly uses ICMP probes, while Linux `traceroute` commonly uses UDP probes by default.

A `*` in traceroute means that a probe did not receive a response within the timeout. It does not necessarily mean the router is offline.

### SOC Relevance

ICMP analysis can help investigate connectivity problems, network mapping, unusual probing, and suspicious traffic patterns.

---

## 12. Important Wireshark Display Filters

| Filter | Purpose |
|---|---|
| `dns` | Displays DNS traffic |
| `http` | Displays HTTP traffic |
| `tls` | Displays TLS traffic |
| `dhcp` | Displays DHCP traffic |
| `arp` | Displays ARP traffic |
| `icmp` | Displays ICMP traffic |
| `tcp` | Displays TCP traffic |
| `udp` | Displays UDP traffic |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Displays initial TCP SYN packets |
| `tcp.stream == 29` | Displays packets belonging to TCP stream 29 |

## Final Revision Points

1. DNS converts domain names into IP addresses.
2. DHCP automatically assigns network configuration.
3. DORA means Discover, Offer, Request, Acknowledge.
4. HTTP uses port 80; HTTPS commonly uses port 443.
5. HTTPS protects HTTP communication using TLS.
6. NAT translates IP addresses; PAT also uses port numbers to share an address.
7. A firewall controls network traffic.
8. IDS
