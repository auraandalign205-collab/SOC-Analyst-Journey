# Week 02 – Networking Fundamentals II
## Complete Theory Notes for SOC Analyst / Blue Team

---

# Table of Contents

1. Domain Name System (DNS)
2. HTTP and HTTPS
3. Dynamic Host Configuration Protocol (DHCP)
4. Network Address Translation (NAT)
5. Firewall
6. Intrusion Detection and Prevention Systems (IDS/IPS)
7. Proxy Servers
8. Virtual Private Networks (VPN)
9. Nmap – Network Scanning
10. Address Resolution Protocol (ARP)
11. Internet Control Message Protocol (ICMP)
12. Important Network Ports
13. Wireshark Display Filters
14. SOC Analyst Revision Guide

---

# 1. Domain Name System (DNS)

## 1.1 Definition

DNS (Domain Name System) translates human-readable domain names into IP addresses.

Computers communicate using IP addresses, but humans find domain names easier to remember.

Example:

- Domain: `google.com`
- IPv4 address: `142.250.186.14` (example address)

DNS works like a phonebook: it helps locate the IP address associated with a domain name.

## 1.2 Why DNS Is Important

- Makes websites easier to access.
- Helps applications locate network services.
- Supports email delivery.
- Allows organizations to manage domain names.
- Provides useful information for network troubleshooting and security monitoring.

## 1.3 How DNS Resolution Works

When a user enters `www.example.com` into a browser:

1. The browser checks its DNS cache.
2. The operating system checks its DNS cache.
3. The device sends a query to its configured DNS resolver if no valid cached result exists.
4. The resolver checks its own cache.
5. If necessary, it queries other DNS servers.
6. The resolver returns the result to the client.
7. The browser uses the returned IP address to connect to the destination.

### Main DNS Components

| Component | Function |
|---|---|
| DNS Client | Sends DNS queries |
| Recursive Resolver | Finds the answer for the client |
| Root Server | Directs queries toward TLD servers |
| TLD Server | Directs queries toward authoritative servers |
| Authoritative Server | Provides authoritative DNS records |

### DNS Resolution Flow

Client → Recursive Resolver → Root Server → TLD Server → Authoritative Server → Resolver → Client

Cached answers may allow a resolver to respond without contacting every server.

## 1.4 Recursive vs Iterative Queries

**Recursive Query**
- The client asks a resolver to obtain the final answer.
- The resolver performs the required lookup work.
- The client normally receives an answer or an error.

**Iterative Query**
- A DNS server may return the best information it has, such as a referral to another DNS server.
- The resolver follows the referral to continue the lookup.

## 1.5 DNS Record Types

| Record | Function |
|---|---|
| A | Maps a name to an IPv4 address |
| AAAA | Maps a name to an IPv6 address |
| MX | Identifies mail servers |
| TXT | Stores text information, including SPF records |
| PTR | Maps an IP address to a domain name |
| NS | Identifies authoritative name servers |
| SOA | Contains DNS zone administrative information |
| CNAME | Creates an alias for another domain name |

**Important:** An MX record with a lower preference value has higher priority.

## 1.6 DNS Ports and Protocols

| Protocol | Port | Purpose |
|---|---:|---|
| UDP | 53 | Common DNS queries and responses |
| TCP | 53 | Zone transfers and DNS responses requiring TCP |

DNS commonly uses UDP, but TCP is also important.

## 1.7 DNS Caching and TTL

DNS caching temporarily stores DNS responses to reduce lookup time and network traffic.

**TTL (Time To Live):**
- Defines how long a DNS record can be cached.
- Measured in seconds.
- After expiration, a resolver may need to obtain a fresh answer.

Example: TTL 300 seconds means the record can remain cached for up to five minutes.

## 1.8 Practical DNS Commands

```cmd
nslookup google.com
nslookup -type=A google.com
nslookup -type=AAAA google.com
nslookup -type=MX google.com
nslookup -type=NS google.com
nslookup -type=TXT google.com
nslookup 8.8.8.8
```

| Command | Purpose |
|---|---|
| `nslookup google.com` | General DNS lookup |
| `-type=A` | IPv4 lookup |
| `-type=AAAA` | IPv6 lookup |
| `-type=MX` | Mail server lookup |
| `-type=NS` | Name server lookup |
| `-type=TXT` | TXT record lookup |
| `nslookup 8.8.8.8` | Reverse DNS lookup attempt |

## 1.9 DNS in Wireshark

Display filter:

```text
dns
```

Important fields:
- Source IP
- Destination IP
- Query name
- Query type
- Response code
- Answer records
- Response time

### Common DNS Response Codes

| Code | Meaning |
|---|---|
| NOERROR | Query completed without DNS error |
| NXDOMAIN | Domain name does not exist |
| SERVFAIL | DNS server failed to complete the query |
| REFUSED | Server refused the query |

A NOERROR response does not always mean an answer record exists. Check the Answer section.

## 1.10 DNS Security Threats

**DNS Spoofing:** False DNS information is provided to redirect users.

**DNS Cache Poisoning:** False DNS information is inserted into a resolver's cache.

**DNS Tunneling:** DNS queries and responses are misused to carry data, potentially for covert communication or data exfiltration.

**DNS Amplification:** DNS infrastructure is abused to generate larger responses toward a victim in a reflection-based denial-of-service attack.

### Suspicious DNS Indicators

- Unusually long or random-looking domain names.
- High volumes of DNS requests.
- Repeated queries to suspicious domains.
- Unexpected DNS servers.
- Unusual TXT record activity.
- Repeated NXDOMAIN responses.

These indicators require investigation and do not independently prove malicious activity.

## 1.11 SOC Relevance

SOC analysts use DNS logs and packet captures to:
- Investigate suspicious domain lookups.
- Identify possible malware communication.
- Detect unusual DNS query patterns.
- Investigate possible DNS tunneling.
- Correlate DNS activity with endpoint and firewall logs.

---

# 2. HTTP and HTTPS

## 2.1 Definition

HTTP (Hypertext Transfer Protocol) is an application-layer protocol used for communication between web clients and servers.

HTTPS is HTTP protected by TLS encryption.

## 2.2 HTTP vs HTTPS

| HTTP | HTTPS |
|---|---|
| Normally unencrypted | Protected using TLS |
| Default port 80 | Default port 443 |
| Data may be readable in packet captures | Application data is encrypted |
| No TLS protection by itself | Provides confidentiality and integrity through TLS |

## 2.3 How HTTP Communication Works

1. User enters a website address.
2. Browser resolves the domain using DNS if necessary.
3. Browser establishes a connection to the server.
4. Browser sends an HTTP request.
5. Server processes the request.
6. Server returns an HTTP response.
7. Browser displays the content.

## 2.4 HTTP Request Structure

A typical HTTP request contains:

- Request method
- Request target/path
- HTTP version
- Headers
- Optional message body

Example:

```http
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
```

## 2.5 HTTP Response Structure

A typical HTTP response contains:

- HTTP version
- Status code
- Status message
- Headers
- Optional response body

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

## 2.6 Common HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieves information |
| POST | Submits information |
| PUT | Replaces a resource |
| PATCH | Partially updates a resource |
| DELETE | Removes a resource |
| HEAD | Retrieves response headers without the response body |
| OPTIONS | Requests supported communication options |

## 2.7 HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 301 | Moved Permanently |
| 302 | Found / Temporary Redirect |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |

### Status Code Categories

- 1xx: Informational
- 2xx: Success
- 3xx: Redirection
- 4xx: Client errors
- 5xx: Server errors

## 2.8 Important HTTP Headers

| Header | Purpose |
|---|---|
| Host | Identifies the requested host |
| User-Agent | Identifies the client software |
| Content-Type | Describes the body format |
| Authorization | Carries authentication credentials or tokens |
| Cookie | Sends stored cookies |
| Set-Cookie | Server instructs the client to store a cookie |
| Referer | Indicates the referring page in applicable requests |

## 2.9 HTTPS and TLS

TLS (Transport Layer Security) protects communication between a client and a server.

TLS provides:
- Confidentiality through encryption.
- Integrity protection.
- Authentication, commonly through server certificates.

### Simplified TLS Handshake

1. Client sends Client Hello.
2. Server responds with Server Hello.
3. Cryptographic parameters are established.
4. Certificate and authentication checks take place as required.
5. Both sides establish the necessary traffic keys.
6. Encrypted application communication begins.

The exact handshake differs between TLS versions.

### Important TLS Terms

| Term | Meaning |
|---|---|
| Certificate | Helps authenticate a server's identity |
| Public Key | Used in public-key cryptography |
| Private Key | Secret key held by its owner |
| Session/Traffic Key | Protects application data |
| Cipher Suite | Defines cryptographic algorithms and parameters |

## 2.10 Common Web Security Threats

**Phishing:** Tricks users into visiting malicious websites or sharing information.

**SQL Injection:** Malicious SQL input may manipulate database queries.

**Cross-Site Scripting (XSS):** Injected scripts execute in a victim's browser.

**Session Hijacking:** An attacker obtains or abuses a valid session.

**Man-in-the-Middle (MITM):** An attacker intercepts or manipulates communication.

## 2.11 Practical Commands and Wireshark Filters

Open a website using HTTP:

```text
http://neverssl.com
```

Open a website using HTTPS:

```text
https://example.com
```

Wireshark filters:

```text
http
tls
tls.handshake.type == 1
tls.handshake.type == 2
```

- Client Hello: TLS handshake type 1.
- Server Hello: TLS handshake type 2.

## 2.12 SOC Relevance

SOC analysts examine:
- Unusual HTTP requests.
- Suspicious domains and URLs.
- Unusual response codes.
- User-Agent information.
- TLS certificate and handshake metadata.
- Unexpected outbound web connections.

HTTPS encrypts application data, but metadata such as IP addresses, ports, packet sizes, and timing may still be observable.

---

# 3. Dynamic Host Configuration Protocol (DHCP)

## 3.1 Definition

DHCP automatically assigns network configuration to devices.

It can provide:
- IP address
- Subnet mask
- Default gateway
- DNS server
- Lease duration

## 3.2 Why DHCP Is Important

Without DHCP, network administrators may need to configure IP settings manually on every device.

DHCP reduces manual configuration and helps prevent address conflicts.

## 3.3 DHCP DORA Process

DORA represents four main DHCP messages.

| Step | Message | Purpose |
|---|---|---|
| 1 | Discover | Client searches for DHCP servers |
| 2 | Offer | Server offers an IP configuration |
| 3 | Request | Client requests the offered configuration |
| 4 | ACK | Server confirms the assignment |

### Simplified Flow

Client → Discover → Server  
Server → Offer → Client  
Client → Request → Server  
Server → ACK → Client

## 3.4 DHCP Ports

| Device Role | Protocol | Port |
|---|---|---:|
| DHCP Server | UDP | 67 |
| DHCP Client | UDP | 68 |

## 3.5 DHCP Lease

A DHCP lease is the period for which a client may use an assigned IP configuration.

A client can renew its lease before expiration.

## 3.6 APIPA

APIPA (Automatic Private IP Addressing) uses:

`169.254.0.0/16`

A device may self-assign an APIPA address when it cannot obtain an IPv4 configuration from DHCP.

It can indicate a DHCP or network connectivity problem.

## 3.7 DHCP Commands

```cmd
ipconfig /all
ipconfig /release
ipconfig /renew
```

| Command | Purpose |
|---|---|
| `ipconfig /all` | Displays detailed network configuration |
| `ipconfig /release` | Releases DHCP configuration |
| `ipconfig /renew` | Requests DHCP configuration |

## 3.8 DHCP in Wireshark

Display filter:

```text
dhcp
```

Inspect:
- Client MAC address.
- Transaction ID.
- Requested IP address.
- Offered IP address.
- DHCP server identifier.
- Lease information.

## 3.9 DHCP Security Threats

**Rogue DHCP Server:** An unauthorized server provides incorrect network settings.

**DHCP Starvation:** An attacker attempts to exhaust available DHCP addresses through many requests.

**Misconfiguration:** Incorrect gateway or DNS settings can disrupt connectivity or redirect traffic.

## 3.10 SOC Relevance

Analysts investigate:
- Unexpected DHCP servers.
- Unusual DHCP activity.
- Repeated address requests.
- Suspicious configuration changes.
- Potential DHCP starvation.

---

# 4. Network Address Translation (NAT)

## 4.1 Definition

NAT translates IP addresses, commonly allowing private network devices to communicate with external networks.

## 4.2 Private IPv4 Address Ranges

| Range | Address Space |
|---|---|
| 10.0.0.0/8 | 10.0.0.0 – 10.255.255.255 |
| 172.16.0.0/12 | 172.16.0.0 – 172.31.255.255 |
| 192.168.0.0/16 | 192.168.0.0 – 192.168.255.255 |

Example:
- `192.168.100.22`: Private IPv4 address.
- `8.8.8.8`: Public IPv4 address.

## 4.3 Types of NAT

**Static NAT**
- Maps one private IP address to one public IP address.
- Mapping is generally fixed.

**Dynamic NAT**
- Maps private IP addresses to available public addresses from a configured pool.

**PAT (Port Address Translation)**
- Allows multiple private devices to share a public IP address.
- Uses different port numbers to track connections.
- Commonly used in home routers.

## 4.4 How PAT Works

Example:

| Internal Device | Internal Port | Shared Public IP |
|---|---:|---|
| 192.168.1.10 | 50001 | 203.0.113.5 |
| 192.168.1.11 | 50002 | 203.0.113.5 |

The router tracks connections using address and port information.

The public IP shown here is an example from a documentation range.

## 4.5 NAT vs PAT

| NAT | PAT |
|---|---|
| Translates IP addresses | Translates addresses and uses ports |
| Can map one-to-one or dynamically | Commonly shares one public IP |
| Does not always require port translation | Uses port translation to distinguish connections |

## 4.6 SOC Relevance

NAT logs can help analysts associate external connections with internal devices.

Useful investigation fields include:
- Internal source IP.
- Translated public IP.
- Source port.
- Destination IP and port.
- Timestamp.

Accurate timestamps and port information are important for correlation.

---

# 5. Firewall

## 5.1 Definition

A firewall monitors and controls incoming and outgoing network traffic according to security rules.

Its purpose is to allow authorized traffic and block unauthorized traffic.

## 5.2 Firewall Directions

**Inbound Traffic:** Traffic entering a device or network.

**Outbound Traffic:** Traffic leaving a device or network.

## 5.3 Firewall Actions

| Action | Purpose |
|---|---|
| Allow | Permits traffic |
| Block | Denies traffic |
| Log | Records traffic activity |

## 5.4 Stateful vs Stateless Firewall

| Stateful Firewall | Stateless Firewall |
|---|---|
| Tracks connection state | Evaluates packets independently |
| Understands established sessions | Does not maintain session context |
| Uses connection information | Uses configured packet rules |

## 5.5 Default Policies

**Default Deny:** Traffic is blocked unless explicitly allowed.

**Default Allow:** Traffic is permitted unless explicitly blocked.

Default deny is commonly preferred in security-sensitive environments.

## 5.6 Windows Firewall Profiles

Windows Firewall provides three profiles:

1. Domain
2. Private
3. Public

Different rules can apply to different network profiles.

## 5.7 Useful Windows Firewall Commands

```powershell
netsh advfirewall show allprofiles
```

Displays the status of firewall profiles.

```powershell
netsh advfirewall firewall show rule name=all
```

Displays configured firewall rules.

## 5.8 Firewall Logs

Firewall logs may contain:
- Timestamp.
- Source IP.
- Destination IP.
- Source port.
- Destination port.
- Protocol.
- Action such as ALLOW or DROP.

A DROP entry indicates that the firewall logged traffic it dropped.

## 5.9 Firewall Security Risks

- Incorrect firewall rules.
- Unnecessary exposed services.
- Overly permissive inbound rules.
- Unauthorized configuration changes.
- Disabled firewall logging.

## 5.10 SOC Relevance

SOC analysts examine firewall logs to:
- Identify blocked connection attempts.
- Investigate unexpected outbound connections.
- Detect unusual ports and destinations.
- Investigate possible scanning.
- Validate security policy enforcement.

---

# 6. Intrusion Detection System (IDS) and Intrusion Prevention System (IPS)

## 6.1 Definition

IDS and IPS technologies help identify suspicious or malicious network activity.

## 6.2 IDS

An Intrusion Detection System monitors activity and generates alerts when suspicious behavior is detected.

It generally does not automatically block traffic.

## 6.3 IPS

An Intrusion Prevention System detects suspicious activity and can actively block it.

It commonly operates inline with network traffic.

## 6.4 IDS vs IPS

| IDS | IPS |
|---|---|
| Detects suspicious activity | Detects and can prevent activity |
| Generates alerts | Can block traffic |
| Usually monitors traffic | Commonly operates inline |

## 6.5 Detection Methods

**Signature-Based Detection**
- Compares activity with known attack patterns.
- Effective for known threats.
- May miss unknown or modified attacks.

**Anomaly-Based Detection**
- Identifies deviations from normal behavior.
- May identify previously unseen activity.
- Can generate more false positives.

**Stateful Protocol Analysis**
- Compares protocol activity with expected protocol behavior.
- Helps identify abnormal protocol use.

## 6.6 Detection Outcomes

| Outcome | Meaning |
|---|---|
| True Positive | Malicious activity correctly detected |
| False Positive | Normal activity incorrectly flagged |
| True Negative | Normal activity correctly identified |
| False Negative | Malicious activity missed |

## 6.7 Snort

Snort is an open-source network intrusion detection and prevention tool.

It can inspect network traffic and identify activity matching configured detection rules.

## 6.8 SOC Relevance

SOC analysts:
- Investigate IDS/IPS alerts.
- Validate suspicious activity.
- Identify false positives.
- Correlate alerts with endpoint and firewall logs.
- Escalate confirmed incidents.

An alert is an investigation starting point, not automatic proof of an attack.

---

# 7. Proxy Servers

## 7.1 Definition

A proxy server acts as an intermediary between a client and another server.

It receives requests and forwards them according to its configuration.

## 7.2 Forward Proxy

A forward proxy handles requests from clients to external servers.

Uses include:
- Web filtering.
- Access control.
- Monitoring user web activity.
- Hiding internal client addresses from destination servers.

## 7.3 Reverse Proxy

A reverse proxy receives requests from external clients and forwards them to backend servers.

Uses include:
- Load balancing.
- Application protection.
- Hiding backend infrastructure.
- Centralized TLS termination.

## 7.4 Transparent Proxy

A transparent proxy can intercept and process traffic without requiring conventional manual proxy configuration on every client.

## 7.5 Proxy Logs

Common log fields:

- Username.
- Source IP.
- Destination domain or IP.
- Timestamp.
- HTTP method.
- Response status.
- Allow or block action.

## 7.6 Proxy Security Concerns

- Unauthorized access to proxy settings.
- Malicious proxy configuration.
- Insecure proxy communication.
- Misuse of proxy services to hide suspicious activity.

## 7.7 SOC Relevance

Proxy logs help analysts investigate:
- Suspicious website access.
- Phishing links.
- Unusual downloads.
- Blocked web requests.
- Unexpected destinations.
- Possible data exfiltration.

---

# 8. Virtual Private Network (VPN)

## 8.1 Definition

A VPN creates a protected communication tunnel between a device or network and a VPN endpoint.

It commonly uses encryption and authentication to protect communication over untrusted networks.

## 8.2 VPN Security Features

- Encryption.
- Authentication.
- Tunneling.
- Protected remote communication.

## 8.3 VPN Types

**Remote Access VPN**
- Connects an individual device to a private network.
- Commonly used by remote employees.

**Site-to-Site VPN**
- Connects two or more networks.
- Commonly used to connect office locations.

**SSL VPN**
- Uses TLS-based technologies for protected remote access.

## 8.4 Common VPN Protocols and Ports

| Protocol | Common Port |
|---|---|
| OpenVPN | UDP/TCP 1194 |
| WireGuard | UDP 51820 |
| IKEv2/IPsec | UDP 500 and 4500 |
| L2TP | UDP 1701; IPsec commonly also uses UDP 500 and 4500 |

Ports can vary according to configuration.

## 8.5 VPN Logs

Important fields:
- Username.
- Source IP address.
- Timestamp.
- Authentication result.
- Device information.
- Connection duration.

## 8.6 VPN Security Risks

- Stolen VPN credentials.
- Weak authentication.
- Unauthorized remote access.
- Suspicious login locations.
- Compromised VPN endpoints.
- Unusual access times.

## 8.7 SOC Relevance

SOC analysts monitor VPN logs to identify:
- Repeated failed login attempts.
- Unusual access patterns.
- Unexpected connection locations.
- Suspicious authentication behavior.
- Potential compromised accounts.

Geolocation differences are investigation clues, not proof of malicious activity.

---

# 9. Nmap – Network Scanning

## 9.1 Definition

Nmap (Network Mapper) is a network discovery and security auditing tool.

It can identify:
- Active hosts.
- Open ports.
- Services.
- Service versions.
- Possible operating systems.

## 9.2 Why Nmap Is Used

- Network inventory.
- Host discovery.
- Port scanning.
- Service identification.
- Security auditing.
- Identifying exposed services.

## 9.3 Common Nmap Commands

### Host Discovery

```bash
nmap -sn 192.168.56.0/24
```

Discovers active hosts without a port scan.

### Basic Scan

```bash
nmap 192.168.56.100
```

Scans common TCP ports.

### Service Detection

```bash
nmap -sV 192.168.56.100
```

Attempts to identify services and versions.

### OS Detection

```bash
sudo nmap -O 192.168.56.100
```

Attempts operating system detection.

### Selected Port Scan

```bash
nmap -p 22,80,443,8080 192.168.56.100
```

Scans selected ports.

### SYN Scan

```bash
sudo nmap -sS 192.168.56.100
```

Performs a TCP SYN scan.

### UDP Scan

```bash
sudo nmap -sU 192.168.56.100
```

Performs a UDP scan.

### Full TCP Port Scan

```bash
sudo nmap -p- 192.168.56.100
```

Scans all TCP ports from 1 to 65535.

## 9.4 Common Port States

| State | Meaning |
|---|---|
| Open | A service is accepting connections |
| Closed | Host responds, but no service is listening |
| Filtered | Filtering prevents Nmap from determining the port state |
| Unfiltered | Port is accessible to the scan, but its open/closed state is not determined |
| Open or Filtered | Nmap cannot distinguish between an open port and filtering |

## 9.5 TCP Three-Way Handshake

TCP normally establishes a connection through:

1. SYN – Client requests a connection.
2. SYN-ACK – Server acknowledges and responds.
3. ACK – Client confirms.

This is called the TCP three-way handshake.

## 9.6 Nmap Security Considerations

- Scanning can generate security alerts.
- Unexpected scans may indicate reconnaissance.
- Open ports increase the attack surface.
- Service versions can reveal outdated software.
- Scanning must be authorized.

## 9.7 SOC Relevance

SOC analysts use Nmap knowledge to:
- Understand network reconnaissance.
- Investigate scanning alerts.
- Identify exposed services.
- Validate asset inventory.
- Assess potential attack surface.

---

# 10. Address Resolution Protocol (ARP)

## 10.1 Definition

ARP (Address Resolution Protocol) maps an IPv4 address to a MAC address on a local network.

Devices use MAC addresses to deliver Ethernet frames within the local network.

## 10.2 Why ARP Is Needed

A device may know the destination IPv4 address but not its MAC address.

ARP helps discover the required MAC address.

## 10.3 How ARP Works

1. Device checks its ARP cache.
2. If no mapping exists, it broadcasts an ARP Request.
3. The device with the matching IPv4 address sends an ARP Reply.
4. The sender stores the mapping in its ARP cache.

## 10.4 ARP Request and Reply

**ARP Request**
- Usually broadcast.
- Asks which device owns a specific IPv4 address.
- Opcode 1.

**ARP Reply**
- Normally sent as a unicast response.
- Provides the matching MAC address.
- Opcode 2.

## 10.5 ARP Cache

The ARP cache temporarily stores IP-to-MAC mappings.

Windows commands:

```cmd
arp -a
arp -d *
```

- `arp -a`: Displays ARP cache entries.
- `arp -d *`: Attempts to delete dynamic ARP cache entries.

## 10.6 ARP Spoofing

ARP spoofing occurs when an attacker sends forged ARP messages to associate an incorrect MAC address with an IP address.

It may allow an attacker to intercept traffic in a Man-in-the-Middle attack.

## 10.7 ARP Spoofing Indicators

- Unexpected IP-to-MAC mapping changes.
- Multiple MAC addresses claiming the same IP.
- Unusual ARP reply activity.
- Unexpected gateway MAC changes.

These indicators require validation because legitimate network changes can also produce them.

## 10.8 ARP in Wireshark

Display filter:

```text
arp
```

Important fields:
- Sender IP address.
- Sender MAC address.
- Target IP address.
- Target MAC address.
- Opcode.

## 10.9 SOC Relevance

SOC analysts monitor ARP traffic to investigate:
- Possible ARP spoofing.
- Gateway impersonation.
- Unexpected MAC address changes.
- Local network communication problems.

---

# 11. Internet Control Message Protocol (ICMP)

## 11.1 Definition

ICMP (Internet Control Message Protocol) is used by network devices to send error messages and diagnostic information.

ICMP for IPv4 uses IP protocol number 1.

ICMP does not use TCP or UDP port numbers.

## 11.2 Why ICMP Is Important

ICMP helps with:
- Connectivity testing.
- Network troubleshooting.
- Reporting unreachable destinations.
- Diagnosing routing problems.
- Identifying TTL expiration.

## 11.3 Common ICMP Types

| Type | Message | Purpose |
|---:|---|---|
| 0 | Echo Reply | Responds to Echo Request |
| 3 | Destination Unreachable | Reports unreachable destination or service |
| 8 | Echo Request | Requests a connectivity response |
| 11 | Time Exceeded | Reports TTL expiration |

## 11.4 Ping

The `ping` command uses ICMP Echo Request and Echo Reply messages.

Example:

```cmd
ping 8.8.8.8
```

A successful response means an ICMP reply was received.

It does not prove that every service or port on the destination is accessible.

## 11.5 TTL (Time To Live)

TTL is an IPv4 header field used to limit packet lifetime.

- Each router normally decreases TTL by one.
- When TTL reaches zero, the packet is discarded.
- The router normally sends an ICMP Time Exceeded message.

## 11.6 Traceroute

Traceroute helps identify the network path toward a destination.

Windows:

```cmd
tracert 8.8.8.8
```

Linux:

```bash
traceroute 8.8.8.8
```

Windows `tracert` commonly uses ICMP probes. Linux `traceroute` commonly uses UDP probes by default.

A `*` means a probe did not receive a response within the timeout. It does not necessarily mean the router is offline.

## 11.7 ICMP in Wireshark

Display filter:

```text
icmp
```

Important fields:
- Source IP.
- Destination IP.
- ICMP Type.
- ICMP Code.
- TTL.
- Echo identifier and sequence number.

## 11.8 ICMP Security Concerns

ICMP may be involved in:
- Network reconnaissance.
- Connectivity probing.
- Flood-based denial-of-service attacks.
- Covert communication through misuse of ICMP payloads.

Not all ICMP traffic is malicious. It is important for normal network operation and troubleshooting.

## 11.9 SOC Relevance

SOC analysts examine ICMP traffic to:
- Investigate unusual probing.
- Identify potential network scanning.
- Troubleshoot connectivity.
- Detect abnormal ICMP patterns.
- Correlate suspicious traffic with other security events.

---

# 12. Important Network Ports

| Port | Protocol / Service | Purpose |
|---:|---|---|
| 20 | FTP Data | FTP data transfer in active mode |
| 21 | FTP | FTP control connection |
| 22 | SSH | Secure remote administration |
| 23 | Telnet | Unencrypted remote terminal |
| 25 | SMTP | Email transfer |
| 53 | DNS | Domain name resolution |
| 67 | DHCP Server | DHCP server communication |
| 68 | DHCP Client | DHCP client communication |
| 69 | TFTP | Trivial File Transfer Protocol |
| 80 | HTTP | Web communication |
| 110 | POP3 | Email retrieval |
| 123 | NTP | Time synchronization |
| 143 | IMAP | Email access |
| 161 | SNMP | Network management |
| 389 | LDAP | Directory services |
| 443 | HTTPS | Encrypted web communication |
| 445 | SMB | Windows file sharing |
| 514 | Syslog | Common syslog transport port |
| 587 | SMTP Submission | Email submission |
| 636 | LDAPS | LDAP over TLS |
| 993 | IMAPS | IMAP over TLS |
| 995 | POP3S | POP3 over TLS |
| 1194 | OpenVPN | Common OpenVPN port |
| 1701 | L2TP | Layer 2 Tunneling Protocol |
| 3306 | MySQL | Database service |
| 3389 | RDP | Remote Desktop Protocol |
| 5432 | PostgreSQL | Database service |
| 8080 | HTTP Alternative | Common alternative web port |
| 51820 | WireGuard | Common WireGuard UDP port |

**Important:** Ports are defaults, not guarantees. Services can be configured to use different ports.

---

# 13. Important Wireshark Display Filters

| Filter | Purpose |
|---|---|
| `dns` | DNS traffic |
| `http` | HTTP traffic |
| `tls` | TLS traffic |
| `dhcp` | DHCP traffic |
| `arp` | ARP traffic |
| `icmp` | ICMP traffic |
| `tcp` | TCP traffic |
| `udp` | UDP traffic |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Initial TCP SYN packets |
| `tcp.flags.reset == 1` | TCP reset packets |
| `tcp.len == 0` | TCP packets with no payload |
| `tcp.stream == 29` | Packets in TCP stream 29 |
| `ip.addr == 192.168.100.22` | Packets involving a specific IP |
| `ip.src == 192.168.100.22` | Packets from a specific source IP |
| `ip.dst == 192.168.100.1` | Packets to a specific destination IP |

---

# 14. SOC Analyst Revision Guide

## 14.1 Important Differences

| Concept | Key Difference |
|---|---|
| DNS vs DHCP | DNS resolves names; DHCP assigns network configuration |
| HTTP vs HTTPS | HTTPS protects HTTP using TLS |
| NAT vs PAT | PAT uses ports to share an address |
| IDS vs IPS | IDS detects; IPS can block |
| Forward vs Reverse Proxy | Forward proxy serves clients; reverse proxy serves backend infrastructure |
| VPN vs Proxy | VPN protects network traffic through a tunnel; proxy forwards selected requests |
| TCP vs UDP | TCP provides connection-oriented reliable delivery; UDP is connectionless |
| ARP vs DNS | ARP resolves IPv4 to MAC; DNS resolves names to IP addresses |
| Ping vs Traceroute | Ping tests reachability; traceroute helps identify the path |
| Open vs Filtered Port | Open accepts connections; filtered cannot be reliably classified due to filtering |

## 14.2 Important SOC Investigation Questions

When analyzing suspicious network activity, ask:

1. What is the source IP address?
2. What is the destination IP address?
3. Which protocol is being used?
4. Which source and destination ports are involved?
5. Is the traffic inbound or outbound?
6. Is the destination expected?
7. Is the activity normal for this device?
8. Is there an associated firewall or endpoint alert?
9. Does the activity repeat?
10. Is there evidence supporting a security incident?

## 14.3 Practical Investigation Workflow

1. Identify the alert or suspicious event.
2. Collect relevant logs and packet captures.
3. Identify source and destination information.
4. Check the protocol and port.
5. Compare activity with normal network behavior.
6. Correlate with firewall, DNS, VPN, and endpoint logs.
7. Document findings.
8. Escalate confirmed suspicious activity according to organizational procedures.

## 14.4 Final Key Points to Memorize

- DNS resolves domain names into IP addresses.
- DHCP assigns IP configuration automatically.
- DORA means Discover, Offer, Request, Acknowledge.
- HTTP uses port 80 by default.
- HTTPS uses port 443 by default.
- TLS protects communication through encryption and integrity.
- NAT translates IP addresses.
- PAT allows multiple devices to share a public IP using ports.
- Firewalls control network traffic.
- IDS detects and alerts.
- IPS can detect and block.
- A proxy acts as an intermediary.
- A VPN creates a protected communication tunnel.
- Nmap discovers hosts and scans ports.
- ARP maps IPv4 addresses to MAC addresses.
- ICMP supports diagnostics and error reporting.
- Wireshark captures and analyzes network traffic.

---

# Conclusion

Week 02 develops practical understanding of networking protocols, network security technologies, and traffic analysis.

These concepts are essential for SOC Analysts because security investigations frequently involve DNS queries, web traffic, DHCP assignments, firewall logs, network scans, ARP activity, and ICMP communication.

**Learning Path:** SOC Analyst / Blue Team

**Documentation:** Week 02 Networking Fundamentals II
