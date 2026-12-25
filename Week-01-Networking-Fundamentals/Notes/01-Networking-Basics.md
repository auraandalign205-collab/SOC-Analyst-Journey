# 01 — Networking Basics

## 1. Introduction to Computer Networking

Computer networking is the process of connecting two or more computing devices so they can communicate and exchange data.

These devices may include:
- Computers and laptops
- Servers
- Smartphones
- Routers and switches
- Printers
- Internet of Things (IoT) devices

**Example:** When a user opens a website, their computer communicates with a web server through a network to request and receive webpage data.

### Why Do We Need Networks?

Networks allow devices to:
- Share files and information.
- Access websites and online services.
- Communicate through email and messaging.
- Share hardware such as printers.
- Access centralized servers and databases.
- Monitor and manage devices remotely.

## 2. How Does a Network Work?

A network uses agreed communication rules called **protocols**.

A simplified communication process:

1. A user performs an action, such as opening a website.
2. The device prepares a request.
3. The request is divided into smaller units of data when required.
4. Network devices forward the data toward its destination.
5. The destination device receives and processes the request.
6. The destination sends a response.

**Example:**

When a user visits `https://example.com`:
- The browser needs to identify the website's server.
- DNS helps resolve the domain name into an IP address.
- The device establishes the required network communication.
- HTTPS carries the web request securely.
- The server sends a response to the browser.

## 3. Basic Networking Terminology

| Term | Meaning |
|---|---|
| Network | Connected devices that communicate |
| Node | Any device connected to a network |
| Host | A device that communicates using a network |
| Server | A system that provides services or resources |
| Client | A system that requests services or resources |
| Protocol | Rules used for communication |
| IP Address | Logical address used to identify a network interface |
| MAC Address | Link-layer hardware address |
| Port | Number identifying a service endpoint |
| Packet | Network-layer data unit |
| Bandwidth | Maximum data transfer capacity |
| Latency | Time taken for data to travel |
| Router | Connects different IP networks |
| Switch | Forwards frames within a local network |

## 4. Types of Networks

### 4.1 PAN — Personal Area Network

A small network around an individual.

**Example:** A smartphone connected to wireless earbuds through Bluetooth.

### 4.2 LAN — Local Area Network

A network covering a limited geographical area.

**Examples:**
- Home network
- University computer laboratory
- Office network

### 4.3 WLAN — Wireless Local Area Network

A LAN that uses wireless communication, usually Wi-Fi.

**Example:** Devices connected to a home Wi-Fi router.

### 4.4 MAN — Metropolitan Area Network

A network that connects locations across a city or metropolitan area.

### 4.5 WAN — Wide Area Network

A network covering a large geographical area, potentially connecting multiple cities or countries.

**Example:** The Internet is the largest example of an interconnected global network.

## 5. Client–Server Model

The client–server model is a networking architecture in which clients request services and servers provide them.

**Example:**

- Client: A user's web browser.
- Server: A computer hosting a website.
- Request: The browser asks for a webpage.
- Response: The server returns webpage data.

### Peer-to-Peer (P2P) Model

In a peer-to-peer network, devices can communicate and share resources directly without depending entirely on a central server.

## 6. IP Address — Internet Protocol Address

An IP address is a logical address assigned to a network interface. It helps identify the source and destination of network communication.

There are two main versions:

- IPv4 — 32-bit address.
- IPv6 — 128-bit address.

**IPv4 example:** `192.168.1.10`

**IPv6 example:** `2001:db8::1`

### Public and Private IP Addresses

**Private IP:** Used inside private networks. Private IPv4 ranges include:

- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

**Public IP:** Used for communication across the public Internet and globally routed networks.

## 7. MAC Address — Media Access Control Address

A MAC address is a link-layer address used for communication on a local network.

Example:

`00:1A:2B:3C:4D:5E`

A conventional MAC address contains 48 bits, usually represented as six hexadecimal groups.

### IP Address vs MAC Address

| IP Address | MAC Address |
|---|---|
| Logical network-layer address | Link-layer address |
| Used for routing between networks | Used for local-link delivery |
| IPv4 is 32 bits | Commonly 48 bits |
| Can change between networks | Usually associated with a network interface |

## 8. Ports and Network Services

A port number identifies a service endpoint used by transport-layer communication.

Examples:

| Port | Protocol / Service |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 445 | SMB |
| 3389 | RDP |

**Example:** A web server commonly receives HTTP traffic on port 80 and HTTPS traffic on port 443.

## 9. Network Protocols

A protocol defines the rules that devices follow when communicating.

Common examples:

- **HTTP:** Transfers web content.
- **HTTPS:** Secure web communication using TLS.
- **DNS:** Resolves domain names.
- **TCP:** Provides reliable, ordered transport.
- **UDP:** Provides connectionless transport.
- **IP:** Handles addressing and routing.
- **SSH:** Provides secure remote access.
- **DHCP:** Automatically provides network configuration.

## 10. What Happens When You Visit a Website?

Consider visiting `https://example.com`.

1. You enter the domain name in your browser.
2. DNS resolves the domain name.
3. Your device determines how to reach the destination IP.
4. If necessary, the device communicates through its gateway.
5. TCP establishes a connection when TCP is used.
6. TLS provides security for HTTPS communication.
7. The browser sends an HTTP request.
8. The web server processes the request.
9. The server sends an HTTP response.
10. The browser displays the webpage.

*Note: Modern websites may also use HTTP/3, which uses QUIC over UDP instead of TCP.*

## 11. Networking from a SOC Analyst's Perspective

A Security Operations Center (SOC) Analyst monitors network activity to identify suspicious behavior and possible security incidents.

Networking knowledge helps an analyst understand:

- Source IP addresses: Where traffic originates.
- Destination IP addresses: Where traffic is going.
- Source and destination ports: Which services are communicating.
- Protocols: How communication is taking place.
- Traffic volume: Whether unusual amounts of data are being transferred.
- Connection patterns: Whether communication looks suspicious.

### Examples of Suspicious Network Activity

| Activity | Possible Security Concern |
|---|---|
| Many failed connections | Port scanning or service discovery |
| Unusual outbound traffic | Possible data exfiltration |
| Unexpected connections to unknown servers | Possible command-and-control communication |
| Repeated connections to unusual ports | Suspicious application or malware activity |
| Unusual DNS requests | Possible DNS tunneling or malicious domains |

These activities are indicators for investigation, not automatic proof of an attack.

## 12. Practical Commands

The following commands help inspect basic network configuration and connectivity.

### Windows

```powershell
ipconfig
```
Displays IP configuration.

```powershell
ipconfig /all
```
Displays detailed network configuration, including DNS and MAC information.

```powershell
ping 8.8.8.8
```
Tests connectivity to a destination using ICMP Echo Requests.

```powershell
tracert example.com
```
Shows the network path toward a destination.

```powershell
arp -a
```
Displays the local ARP cache.

```powershell
netstat -ano
```
Displays network connections and associated process IDs.

### Linux

```bash
ip addr
```
Displays network interfaces and IP addresses.

```bash
ip route
```
Displays routing information.

```bash
ping 8.8.8.8
```
Tests network connectivity.

```bash
ss -tulnp
```
Displays listening TCP/UDP sockets and associated process information where permissions allow.

## 13. Key Takeaways

- A network connects devices for communication and resource sharing.
- Protocols define how devices communicate.
- IP addresses identify network interfaces for IP communication.
- MAC addresses support communication on a local network link.
- Ports identify transport-layer service endpoints.
- Routers connect IP networks, while switches forward local network frames.
- A SOC Analyst uses network information to investigate suspicious activity.

## 14. Learning Status

- [ ] Understand the meaning of computer networking.
- [ ] Understand network types.
- [ ] Understand client–server and peer-to-peer models.
- [ ] Understand IP and MAC addresses.
- [ ] Understand ports and protocols.
- [ ] Understand the basic process of visiting a website.
- [ ] Practice the listed network commands.
- [ ] Explain the SOC relevance of networking.
