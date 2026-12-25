# 05 — IPv6 and MAC Addressing

## 1. Introduction to IPv6

IPv6 stands for **Internet Protocol Version 6**.

It is the newer version of the Internet Protocol, designed to provide a much larger address space than IPv4.

IPv4 uses 32-bit addresses, while IPv6 uses 128-bit addresses.

### Why Was IPv6 Introduced?

IPv4 provides approximately 4.3 billion possible addresses, which became insufficient for the growing number of Internet-connected devices.

IPv6 was introduced to provide:

- A significantly larger address space.
- Improved support for network auto-configuration.
- More efficient address allocation.
- Better support for end-to-end communication.
- Simplified packet-header structure compared with IPv4.

## 2. IPv6 Address Structure

An IPv6 address contains 128 bits.

It is represented using hexadecimal notation and divided into eight groups called hextets.

Each hextet contains 16 bits and is separated by a colon.

**Example:**

`2001:0db8:0000:0000:0000:ff00:0042:8329`

### IPv6 Structure

| Component | Description |
|---|---|
| Total bits | 128 bits |
| Number of hextets | 8 |
| Bits per hextet | 16 |
| Number system | Hexadecimal |
| Separator | Colon (`:`) |

Hexadecimal uses sixteen symbols:

`0 1 2 3 4 5 6 7 8 9 A B C D E F`

Letters A–F represent decimal values 10–15.

## 3. IPv6 Address Shortening

IPv6 addresses can contain many consecutive zeros. Two rules make them shorter and easier to read.

### Rule 1 — Remove Leading Zeros

Leading zeros can be removed from each hextet.

Example:

`2001:0db8:0000:0000:0000:ff00:0042:8329`

Becomes:

`2001:db8:0:0:0:ff00:42:8329`

### Rule 2 — Replace Consecutive Zero Hextets

One continuous sequence of zero hextets can be replaced by `::`.

Example:

`2001:db8:0:0:0:ff00:42:8329`

Becomes:

`2001:db8::ff00:42:8329`

**Important rules:**

- `::` can be used only once in an IPv6 address.
- Leading zeros can be removed from each hextet.
- A zero hextet must not be confused with a zero inside another hextet.

## 4. Important IPv6 Address Types

### 4.1 Global Unicast Address

Global Unicast Addresses are globally routable IPv6 addresses.

The commonly allocated global unicast range is:

`2000::/3`

These addresses are used for communication across IPv6 networks.

### 4.2 Link-Local Address

Link-local addresses are used for communication on the local network link.

Range:

`fe80::/10`

They are not routed across routers.

Devices commonly configure link-local addresses automatically.

### 4.3 Unique Local Address (ULA)

Unique Local Addresses are intended for private communication within networks.

Range:

`fc00::/7`

They are not intended to be globally routed across the public Internet.

### 4.4 Loopback Address

The IPv6 loopback address is:

`::1`

It allows a device to communicate with itself.

It is equivalent in purpose to IPv4 `127.0.0.1`.

### 4.5 Unspecified Address

The IPv6 unspecified address is:

`::`

It represents the absence of a specified address.

It is commonly used as a source address before a device has configured an appropriate address.

### 4.6 Multicast Address

IPv6 multicast addresses begin with:

`ff00::/8`

They identify groups of network interfaces that are intended to receive the traffic.

## 5. IPv6 Does Not Use Broadcast

Unlike IPv4, IPv6 does not use broadcast addressing.

Instead, IPv6 uses multicast for communication with groups of devices.

This is an important difference when analyzing network traffic.

| IPv4 | IPv6 |
|---|---|
| Supports broadcast | Does not use broadcast |
| Supports multicast | Supports multicast |
| Uses ARP for IPv4-to-MAC resolution | Uses Neighbor Discovery Protocol |
| Uses 32-bit addresses | Uses 128-bit addresses |

## 6. IPv6 Address Configuration

IPv6 addresses can be configured in different ways.

### Static Configuration

An administrator manually assigns an IPv6 address.

### SLAAC — Stateless Address Autoconfiguration

SLAAC allows a device to configure its own IPv6 address using information advertised by a router.

### DHCPv6 — Dynamic Host Configuration Protocol for IPv6

DHCPv6 provides IPv6 configuration information through a DHCPv6 server.

Depending on the network configuration, SLAAC and DHCPv6 may be used separately or together.

## 7. Neighbor Discovery Protocol (NDP)

Neighbor Discovery Protocol is used by IPv6 devices to discover and communicate with neighboring devices on the local link.

It uses ICMPv6 messages.

Important NDP message types include:

- Router Solicitation (RS).
- Router Advertisement (RA).
- Neighbor Solicitation (NS).
- Neighbor Advertisement (NA).
- Redirect.

### Neighbor Solicitation and Advertisement

These messages help IPv6 devices discover the link-layer address associated with an IPv6 neighbor.

**IPv4 comparison:**

ARP performs IPv4-to-MAC address resolution.

IPv6 uses Neighbor Discovery Protocol instead of ARP.

## 8. IPv6 Security Considerations

IPv6 introduces important monitoring and security considerations.

### 8.1 Rogue Router Advertisement

A malicious or unauthorized device may send false Router Advertisement messages.

Possible impact:

- Devices may select an incorrect default router.
- Traffic may be redirected.
- Network communication may be disrupted.

### 8.2 IPv6 Misconfiguration

Incorrect IPv6 firewall or network configuration may allow traffic that administrators did not intend to permit.

### 8.3 IPv6 Tunneling

IPv6 traffic may be carried over IPv4 networks using tunneling mechanisms.

Unexpected tunnels can create monitoring challenges.

### 8.4 Dual-Stack Monitoring Gaps

A network using both IPv4 and IPv6 is called a dual-stack network.

If security monitoring focuses only on IPv4, suspicious IPv6 activity may go unnoticed.

**SOC relevance:** Analysts should check both IPv4 and IPv6 traffic when investigating network incidents.

## 9. IPv6 Practical Commands

### Windows

Display IPv4 and IPv6 configuration:

```powershell
ipconfig /all
```

Display IPv6 routing information:

```powershell
route print -6
```

Display IPv6 neighbor information:

```powershell
netsh interface ipv6 show neighbors
```

Test IPv6 loopback:

```powershell
ping ::1
```

### Linux

Display IPv6 addresses:

```bash
ip -6 addr
```

Display IPv6 routes:

```bash
ip -6 route
```

Display IPv6 neighbors:

```bash
ip -6 neigh
```

Test IPv6 loopback:

```bash
ping -6 ::1
```

## 10. Introduction to MAC Addressing

MAC stands for **Media Access Control**.

A MAC address is a link-layer address used to identify a network interface for communication on a local network link.

It is commonly associated with Ethernet and Wi-Fi interfaces.

**Example:**

`00:1A:2B:3C:4D:5E`

### MAC Address Structure

A conventional 48-bit MAC address contains six groups of hexadecimal digits.

Each group represents 8 bits.

| Component | Description |
|---|---|
| Total length | 48 bits |
| Number of groups | 6 |
| Bits per group | 8 |
| Number system | Hexadecimal |
| Common separator | Colon or hyphen |

## 11. OUI — Organizationally Unique Identifier

The first 24 bits of a conventional 48-bit MAC address are commonly called the OUI.

OUI stands for **Organizationally Unique Identifier**.

It identifies an address block assigned to an organization or manufacturer.

The remaining 24 bits are used to identify an interface within that assigned block.

**Example:**

`00:1A:2B:3C:4D:5E`

- OUI portion: `00:1A:2B`
- Remaining portion: `3C:4D:5E`

An OUI lookup can help identify the registered organization associated with an address block.

**Important:** A MAC address can be changed or spoofed. The manufacturer information is not reliable proof of a device's identity.

## 12. MAC Address Types

### 12.1 Unicast MAC Address

A unicast MAC address identifies one network interface as the intended destination.

### 12.2 Multicast MAC Address

A multicast MAC address identifies a group of interfaces.

Ethernet multicast addresses have the least significant bit of the first octet set to 1.

### 12.3 Broadcast MAC Address

The Ethernet broadcast address is:

`FF:FF:FF:FF:FF:FF`

It is used to send a frame to all devices on the local broadcast domain.

## 13. MAC Address Spoofing

MAC spoofing is the process of changing or impersonating a network interface's MAC address.

It can be used for legitimate privacy or testing purposes, but attackers may also use it to disguise a device.

### Possible Security Concerns

- Impersonating another local device.
- Bypassing weak MAC-based access controls.
- Making device identification more difficult.
- Supporting certain local network attacks.

A MAC address should never be treated as strong authentication by itself.

## 14. IP Address vs MAC Address

| Feature | IP Address | MAC Address |
|---|---|---|
| Layer | Network Layer | Data Link Layer |
| Purpose | Logical addressing | Local-link addressing |
| Common IPv4 size | 32 bits | 48 bits |
| Common IPv6 size | 128 bits | 48 bits |
| Format | Decimal or hexadecimal notation | Hexadecimal |
| Main use | Routing and IP communication | Frame delivery on local links |
| Example | 192.168.1.10 | 00:1A:2B:3C:4D:5E |

## 15. Practical MAC Address Commands

### Windows

Display MAC addresses:

```powershell
getmac
```

Display detailed interface information:

```powershell
ipconfig /all
```

Display the ARP cache:

```powershell
arp -a
```

Display IPv6 neighbor information:

```powershell
netsh interface ipv6 show neighbors
```

### Linux

Display network interfaces and MAC addresses:

```bash
ip link show
```

Display IPv4 neighbor entries:

```bash
ip neigh
```

Display IPv6 neighbor entries:

```bash
ip -6 neigh
```

## 16. IPv6 and MAC Addressing in SOC Operations

SOC Analysts use IP and MAC address information to understand network activity and investigate suspicious behavior.

### Example 1 — Unexpected MAC Address

A device's IP address is associated with a different MAC address than previously observed.

An analyst should investigate:

- Whether the device changed its network interface.
- Whether a legitimate device replacement occurred.
- Whether duplicate IP addresses exist.
- Whether MAC spoofing or ARP-related attacks are possible.

### Example 2 — Rogue IPv6 Router Advertisement

An endpoint receives unexpected Router Advertisement messages.

An analyst should investigate:

- The source IPv6 address.
- The source MAC address.
- Whether the sender is an authorized router.
- Whether the network configuration changed.
- Whether other endpoints received the same advertisement.

### Example 3 — IPv6 Monitoring Gap

An organization monitors IPv4 traffic but has not configured equivalent IPv6 monitoring.

An attacker may attempt to use IPv6 communication to avoid existing detection controls.

The SOC team should verify IPv6 visibility, firewall rules, and endpoint telemetry.

## 17. Key Takeaways

- IPv6 uses 128-bit addresses.
- IPv6 addresses use hexadecimal notation.
- IPv6 has eight 16-bit hextets.
- IPv6 supports address shortening using leading-zero removal and `::`.
- Important IPv6 types include global unicast, link-local, unique local, loopback, unspecified, and multicast.
- IPv6 does not use broadcast.
- IPv6 uses Neighbor Discovery Protocol instead of ARP.
- A conventional MAC address contains 48 bits.
- The first 24 bits commonly represent the OUI.
- MAC addresses can be spoofed.
- SOC Analysts should monitor both IPv4 and IPv6 traffic.

## 18. Learning Status

- [ ] Explain IPv6 addressing.
- [ ] Understand IPv6 address structure.
- [ ] Apply IPv6 shortening rules.
- [ ] Identify important IPv6 address ranges.
- [ ] Explain why IPv6 does not use broadcast.
- [ ] Understand SLAAC and DHCPv6.
- [ ] Explain Neighbor Discovery Protocol.
- [ ] Identify IPv6 security concerns.
- [ ] Explain MAC address structure.
- [ ] Understand OUI.
- [ ] Differentiate unicast, multicast, and broadcast MAC addresses.
- [ ] Explain MAC spoofing.
- [ ] Use commands to inspect IPv6 and MAC information.
- [ ] Explain IPv6 and MAC relevance to SOC operations.
