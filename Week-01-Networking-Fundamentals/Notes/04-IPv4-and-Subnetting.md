# 04 — IPv4 and Subnetting

## 1. Introduction to IPv4

IPv4 stands for **Internet Protocol Version 4**.

It is a network-layer addressing protocol used to identify source and destination devices in IP communication.

An IPv4 address contains 32 bits, divided into four groups called octets.

Each octet contains 8 bits.

**Example:**

`192.168.1.10`

An IPv4 address is commonly written in dotted-decimal notation.

### IPv4 Structure

| Component | Description |
|---|---|
| Total bits | 32 bits |
| Number of octets | 4 |
| Bits per octet | 8 |
| Value of each octet | 0–255 |
| Notation | Dotted decimal |

An IPv4 address consists of a network portion and a host portion. The subnet mask or prefix length determines how these portions are divided.

## 2. Binary and Decimal Representation

Computers process network addresses in binary.

Binary uses two digits:

- 0
- 1

Each IPv4 octet contains 8 bits.

### Binary Place Values

| Bit Position | Decimal Value |
|---|---:|
| 1st | 128 |
| 2nd | 64 |
| 3rd | 32 |
| 4th | 16 |
| 5th | 8 |
| 6th | 4 |
| 7th | 2 |
| 8th | 1 |

### Example: Convert Binary to Decimal

Binary:

`11000000`

Calculation:

128 + 64 = 192

Therefore:

`11000000 = 192`

Another example:

`00001010`

Calculation:

8 + 2 = 10

Therefore:

`00001010 = 10`

### Example IPv4 Binary Representation

IPv4 address:

`192.168.1.10`

Binary:

`11000000.10101000.00000001.00001010`

Each group contains exactly 8 bits.

## 3. Public and Private IPv4 Addresses

IPv4 addresses can be public or private.

### Private IPv4 Addresses

Private addresses are used inside private networks and are not directly routed across the public Internet.

The three private IPv4 ranges defined by RFC 1918 are:

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

### Public IPv4 Addresses

Public IPv4 addresses are globally unique addresses used for communication across the public Internet.

They are assigned through the relevant Internet address allocation system.

**SOC relevance:** Analysts identify whether an IP address belongs to an internal private network or an external public network.

## 4. Special IPv4 Address Ranges

| Address / Range | Purpose |
|---|---|
| 127.0.0.0/8 | Loopback |
| 169.254.0.0/16 | Link-local / APIPA |
| 0.0.0.0 | Unspecified address; also used as a wildcard in some contexts |
| 255.255.255.255 | Limited broadcast |
| 224.0.0.0/4 | IPv4 multicast |

### Important Concepts

**Loopback:** Used by a device to communicate with itself. A common address is `127.0.0.1`.

**APIPA:** Automatic Private IP Addressing. Windows may assign an address in `169.254.0.0/16` when normal IPv4 configuration through DHCP is unavailable.

**Broadcast:** Sends traffic to all applicable devices on a local broadcast domain.

**Multicast:** Sends traffic to a group of interested receivers.

## 5. What Is a Subnet?

A subnet is a logical subdivision of an IP network.

Subnetting divides a larger network into smaller networks.

### Why Is Subnetting Used?

- Organizes network devices.
- Reduces unnecessary broadcast traffic.
- Separates departments or network segments.
- Supports more efficient IP address allocation.
- Helps apply network security policies.
- Limits the impact of some network incidents.

**Example:**

A company may use separate subnets for:

- Human Resources.
- Finance.
- IT department.
- Guest Wi-Fi.
- Servers.

This helps control communication between different network segments.

## 6. Subnet Mask

A subnet mask determines which bits of an IPv4 address represent the network portion and which represent the host portion.

Example:

IP address:

`192.168.1.10`

Subnet mask:

`255.255.255.0`

CIDR prefix:

`/24`

The `/24` indicates that the first 24 bits represent the network portion.

The remaining 8 bits represent the host portion.

## 7. CIDR — Classless Inter-Domain Routing

CIDR is a method of representing IP network prefixes.

It uses a slash followed by the number of network bits.

Examples:

- `/8`
- `/16`
- `/24`
- `/25`
- `/26`

### CIDR and Subnet Masks

| CIDR | Subnet Mask |
|---|---|
| /8 | 255.0.0.0 |
| /16 | 255.255.0.0 |
| /24 | 255.255.255.0 |
| /25 | 255.255.255.128 |
| /26 | 255.255.255.192 |
| /27 | 255.255.255.224 |
| /28 | 255.255.255.240 |
| /29 | 255.255.255.248 |
| /30 | 255.255.255.252 |

## 8. Network Bits and Host Bits

IPv4 always contains 32 bits.

The number of network bits is determined by the CIDR prefix.

**Formula:**

Host bits = 32 − Prefix length

Example:

For `/26`:

- Network bits = 26.
- Host bits = 32 − 26 = 6.

Therefore, six bits are available for host addresses.

## 9. Total Addresses and Usable Hosts

For a conventional IPv4 subnet:

**Total addresses = 2^(Host bits)**

For a conventional subnet with a network address and broadcast address:

**Usable host addresses = Total addresses − 2**

### Common Subnet Sizes

| CIDR | Host Bits | Total Addresses | Usable Hosts |
|---|---:|---:|---:|
| /24 | 8 | 256 | 254 |
| /25 | 7 | 128 | 126 |
| /26 | 6 | 64 | 62 |
| /27 | 5 | 32 | 30 |
| /28 | 4 | 16 | 14 |
| /29 | 3 | 8 | 6 |
| /30 | 2 | 4 | 2 |

*Note: The conventional usable-host formula has exceptions, including /31 point-to-point networks and /32 host routes.*

## 10. Important Subnetting Terms

### Network Address

The first address in a conventional subnet. It identifies the subnet itself.

### Broadcast Address

The last address in a conventional IPv4 subnet. It is used to send traffic to all hosts in that subnet.

### First Usable IP

The address immediately after the network address.

### Last Usable IP

The address immediately before the broadcast address.

### Default Gateway

The router interface a device uses to reach destinations outside its local subnet.

## 11. Subnetting Example — /26

Given:

`192.168.10.77/26`

### Step 1 — Find the Subnet Mask

`/26` means 26 network bits.

Subnet mask:

`255.255.255.192`

### Step 2 — Find the Host Bits

32 − 26 = 6 host bits.

### Step 3 — Find the Total Addresses

2^6 = 64 addresses.

### Step 4 — Find the Block Size

256 − 192 = 64.

The last octet subnet ranges are:

- 0–63
- 64–127
- 128–191
- 192–255

### Step 5 — Find the Network Range

The given IP ends in 77.

77 belongs to the range 64–127.

Therefore:

- Network address: `192.168.10.64`
- Broadcast address: `192.168.10.127`
- First usable: `192.168.10.65`
- Last usable: `192.168.10.126`

### Final Answer

| Item | Result |
|---|---|
| Given IP | 192.168.10.77/26 |
| Subnet Mask | 255.255.255.192 |
| Network Address | 192.168.10.64 |
| First Usable IP | 192.168.10.65 |
| Last Usable IP | 192.168.10.126 |
| Broadcast Address | 192.168.10.127 |
| Total Addresses | 64 |
| Usable Hosts | 62 |

## 12. Subnetting Example — /27

Given:

`192.168.10.45/27`

### Step 1 — Find the Subnet Mask

`255.255.255.224`

### Step 2 — Find the Host Bits

32 − 27 = 5.

### Step 3 — Calculate Total Addresses

2^5 = 32.

### Step 4 — Calculate Block Size

256 − 224 = 32.

Subnet ranges:

- 0–31
- 32–63
- 64–95
- 96–127
- 128–159
- 160–191
- 192–223
- 224–255

The given IP `.45` belongs to the range 32–63.

### Final Answer

| Item | Result |
|---|---|
| Given IP | 192.168.10.45/27 |
| Subnet Mask | 255.255.255.224 |
| Network Address | 192.168.10.32 |
| First Usable IP | 192.168.10.33 |
| Last Usable IP | 192.168.10.62 |
| Broadcast Address | 192.168.10.63 |
| Total Addresses | 32 |
| Usable Hosts | 30 |

## 13. Subnetting Example — /28

Given:

`192.168.50.35/28`

### Step 1 — Subnet Mask

`255.255.255.240`

### Step 2 — Host Bits

32 − 28 = 4.

### Step 3 — Total Addresses

2^4 = 16.

### Step 4 — Block Size

256 − 240 = 16.

Subnet ranges:

- 0–15
- 16–31
- 32–47
- 48–63
- 64–79
- 80–95
- 96–111
- 112–127
- 128–143
- 144–159
- 160–175
- 176–191
- 192–207
- 208–223
- 224–239
- 240–255

The given IP `.35` belongs to the range 32–47.

### Final Answer

| Item | Result |
|---|---|
| Given IP | 192.168.50.35/28 |
| Subnet Mask | 255.255.255.240 |
| Network Address | 192.168.50.32 |
| First Usable IP | 192.168.50.33 |
| Last Usable IP | 192.168.50.46 |
| Broadcast Address | 192.168.50.47 |
| Total Addresses | 16 |
| Usable Hosts | 14 |

## 14. Dividing a Network into Smaller Subnets

Suppose an organization has:

`10.0.2.0/24`

It needs four equal-sized subnets.

A `/24` network has 256 total addresses.

Dividing it into four equal blocks gives:

256 ÷ 4 = 64 addresses per subnet.

Each new subnet uses `/26`.

| Subnet | Network Address | First Usable | Last Usable | Broadcast |
|---|---|---|---|---|
| 1 | 10.0.2.0/26 | 10.0.2.1 | 10.0.2.62 | 10.0.2.63 |
| 2 | 10.0.2.64/26 | 10.0.2.65 | 10.0.2.126 | 10.0.2.127 |
| 3 | 10.0.2.128/26 | 10.0.2.129 | 10.0.2.190 | 10.0.2.191 |
| 4 | 10.0.2.192/26 | 10.0.2.193 | 10.0.2.254 | 10.0.2.255 |

Each subnet contains 64 total addresses and 62 conventional usable host addresses.

## 15. Common Subnetting Formulas

| Requirement | Formula |
|---|---|
| Host bits | 32 − Prefix |
| Total addresses | 2^(Host bits) |
| Conventional usable hosts | Total addresses − 2 |
| Block size | 256 − interesting subnet-mask octet |
| Network address | First address in the subnet range |
| Broadcast address | Last address in the subnet range |

## 16. Practical Windows Commands

### Display IP Configuration

```powershell
ipconfig
```

### Display Detailed Network Configuration

```powershell
ipconfig /all
```

### Display Routing Table

```powershell
route print
```

### Test Local Gateway

```powershell
ping 192.168.1.1
```

Replace the example address with your actual default gateway.

### Display ARP Cache

```powershell
arp -a
```

## 17. IPv4 and Subnetting in SOC Operations

Subnetting knowledge helps a SOC Analyst understand an organization's internal network structure.

### Example 1 — Identify Internal Traffic

An alert reports communication between:

- Source: `192.168.10.20`
- Destination: `192.168.10.50`

An analyst can determine whether both addresses belong to the same subnet by checking the subnet mask and network prefix.

### Example 2 — Detect Unexpected Network Communication

A workstation in a user subnet communicates with an unfamiliar server subnet.

The analyst should investigate:

- Source and destination IPs.
- Network ownership.
- Firewall rules.
- Expected communication paths.
- Relevant endpoint and network logs.

### Example 3 — Understand Network Segmentation

A company separates employee devices and servers into different subnets.

This allows security teams to apply access restrictions and monitor communication between network segments.

## 18. Key Takeaways

- IPv4 contains 32 bits and four oct
