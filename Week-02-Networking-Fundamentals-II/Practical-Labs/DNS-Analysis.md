# DNS Analysis – Practical Lab

## 1. Lab Overview

**Topic:** Domain Name System (DNS) Analysis  
**Category:** Networking Fundamentals – Week 02  
**Tools Used:**
- Windows Command Prompt
- Wireshark
- Internet connection

## 2. Objective

The purpose of this lab was to understand how DNS translates domain names into IP addresses, investigate different DNS record types, and analyze DNS queries and responses using Wireshark.

## 3. DNS Fundamentals

DNS stands for Domain Name System.

It translates human-readable domain names into IP addresses so that devices can communicate with servers over a network.

**Example:**

- Domain: `google.com`
- IPv4 address: `142.250.186.14` (observed during this lab)

DNS commonly uses:
- UDP port 53 for regular queries.
- TCP port 53 for certain DNS operations and larger responses.

## 4. Practical Commands

### 4.1 Basic DNS Lookup

**Command:**

```cmd
nslookup google.com
```

**Purpose:** Retrieves DNS information for a domain.

**Observation:** The DNS server used was `192.168.100.1`. The lookup returned IPv4 and IPv6 address information.

### 4.2 A Record Lookup

**Command:**

```cmd
nslookup -type=A chatgpt.com
```

**Purpose:** Retrieves IPv4 addresses associated with a domain.

**Observed Results:**
- `172.64.155.209`
- `104.18.32.47`

### 4.3 AAAA Record Lookup

**Command:**

```cmd
nslookup -type=AAAA chatgpt.com
```

**Purpose:** Retrieves IPv6 addresses associated with a domain.

**Observation:** The lookup returned IPv6 address records.

### 4.4 MX Record Lookup

**Command:**

```cmd
nslookup -type=MX google.com
```

**Purpose:** Identifies the mail servers responsible for receiving email for a domain.

**Observation:** The result included `smtp.google.com` with preference value `10`.

**Important:** A lower MX preference value indicates a higher delivery priority.

### 4.5 TXT Record Lookup

**Command:**

```cmd
nslookup -type=TXT google.com
```

**Purpose:** Retrieves text-based DNS records.

**Observation:** The local DNS resolver refused the TXT query. A second lookup using Google's public DNS resolver returned TXT information, including an SPF record:

`v=spf1 include:_spf.google.com ~all`

### 4.6 PTR Record Lookup

**Command:**

```cmd
nslookup 8.8.8.8
```

**Purpose:** Performs reverse DNS lookup to find a domain name associated with an IP address.

**Observed Result:** `dns.google`

### 4.7 NS Record Lookup

**Command:**

```cmd
nslookup -type=NS google.com
```

**Purpose:** Identifies the authoritative name servers for a domain.

**Observation:** Google's name servers were returned.

### 4.8 SOA Record Lookup

**Command:**

```cmd
nslookup -type=SOA google.com
```

**Purpose:** Retrieves Start of Authority information for a DNS zone.

**Observed Information Included:**
- Primary name server: `ns1.google.com`
- Responsible administrator: `dns-admin.google.com`
- Serial number
- Refresh interval
- Retry interval
- Expiration interval
- Default TTL

## 5. Wireshark DNS Analysis

**Display Filter:**

```text
dns
```

**Observed DNS Query:**

- Source IP: `192.168.100.22`
- Destination IP: `192.168.100.1`
- Query name: `docs.google.com`

**Observed DNS Response:**

- DNS response contained 8 A records.
- One observed IPv4 address: `142.251.151.19`
- Response time: approximately `41.98 ms`

### Packet Analysis

The DNS query was sent from the client to the configured DNS resolver. The resolver returned DNS information containing multiple IPv4 addresses.

This demonstrated how DNS queries and responses can be examined at packet level using Wireshark.

## 6. Common DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a domain to an IPv4 address |
| AAAA | Maps a domain to an IPv6 address |
| CNAME | Creates an alias for another domain |
| MX | Identifies mail servers |
| TXT | Stores text-based information |
| NS | Identifies authoritative name servers |
| PTR | Performs reverse DNS lookup |
| SOA | Provides DNS zone authority information |

## 7. Security Operations Center (SOC) Relevance

DNS monitoring is important for SOC Analysts because attackers may abuse DNS for malicious communication.

A SOC Analyst should investigate:

- **Suspicious Domains:** Connections to known malicious domains.
- **DNS Tunneling:** Using DNS queries to transfer hidden data.
- **Domain Generation Algorithms (DGA):** Automatically generated suspicious domains.
- **Command and Control (C2):** DNS communication used by compromised systems to contact attacker infrastructure.
- **DNS Spoofing:** Attempts to provide false DNS information.

## 8. Important Learning Points

1. DNS translates domain names into IP addresses.
2. DNS commonly uses UDP port 53.
3. TCP port 53 is also used in specific situations.
4. A records contain IPv4 addresses.
5. AAAA records contain IPv6 addresses.
6. MX records identify mail servers.
7. PTR records support reverse DNS lookups.
8. Wireshark can capture and analyze DNS queries and responses.

## 9. Conclusion

This practical lab provided hands-on experience with DNS lookup commands and DNS packet analysis.

Different DNS record types were investigated, and Wireshark was used to observe communication between the client and DNS resolver.

These skills are useful for SOC Analysts when investigating suspicious DNS activity and potential network threats.
