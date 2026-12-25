# 02 — OSI and TCP/IP Models

## 1. Introduction

Network communication involves multiple processes, including data preparation, addressing, transmission, routing, and delivery.

To understand these processes, networking uses layered models.

Two important networking models are:

1. **OSI Model** — Open Systems Interconnection Model.
2. **TCP/IP Model** — Transmission Control Protocol / Internet Protocol Model.

These models divide network communication into layers. Each layer performs specific tasks and works with the layers above and below it.

### Why Are Layered Models Important?

Layered models help us:

- Understand how network communication works.
- Identify where a network problem occurs.
- Understand the responsibilities of network protocols.
- Troubleshoot connectivity issues systematically.
- Analyze network traffic.
- Investigate security incidents.

## 2. OSI Model — Open Systems Interconnection

The OSI model is a conceptual framework that describes network communication using seven layers.

Each layer has a specific responsibility.

<text color="secondary" weight="medium">The seven layers, from top to bottom:</text>

| Layer | Name | Main Responsibility |
|---|---|---|
| 7 | Application | Network services for applications |
| 6 | Presentation | Data format, encryption, and compression |
| 5 | Session | Establishing and managing communication sessions |
| 4 | Transport | End-to-end transport and port addressing |
| 3 | Network | Logical addressing and routing |
| 2 | Data Link | Local delivery using frames and MAC addresses |
| 1 | Physical | Transmission of raw bits |

### OSI Memory Tricks

**Top to Bottom (Layer 7 to Layer 1):**

All People Seem To Need Data Processing.

**Bottom to Top (Layer 1 to Layer 7):**

Please Do Not Throw Sausage Pizza Away.

## 3. Detailed Explanation of the Seven OSI Layers

### Layer 7 — Application Layer

The Application Layer provides network services that applications use to communicate.

It is the layer closest to the end user.

**Examples of protocols:**

- HTTP — Hypertext Transfer Protocol
- HTTPS — Hypertext Transfer Protocol Secure
- DNS — Domain Name System
- SMTP — Simple Mail Transfer Protocol
- FTP — File Transfer Protocol
- SSH — Secure Shell
- SMB — Server Message Block

**Example:**

When a user opens a website, the browser uses HTTP or HTTPS to communicate with the web server.

**SOC Analyst relevance:**

An analyst may inspect:

- Requested URLs.
- Domain names.
- HTTP methods.
- User-Agent headers.
- Suspicious web requests.
- Unusual application communication.

### Layer 6 — Presentation Layer

The Presentation Layer deals with how data is represented and understood between systems.

Its commonly described responsibilities include:

1. Data translation and formatting.
2. Encryption and decryption.
3. Compression and decompression.

**Examples:**

- Character encoding such as UTF-8.
- Data formats such as JSON.
- Encryption-related presentation concepts.
- Compression formats.

TLS is commonly associated with encryption in simplified OSI explanations, although in real network stacks it does not fit perfectly into one OSI layer.

**SOC Analyst relevance:**

An analyst may investigate encrypted traffic, certificate problems, suspicious encoded data, or unusual data formats.

### Layer 5 — Session Layer

The Session Layer manages communication sessions between applications.

Its conceptual responsibilities include:

- Establishing sessions.
- Maintaining sessions.
- Managing communication.
- Terminating sessions.

**Example:**

A communication session between two applications must be maintained while data is exchanged.

**SOC Analyst relevance:**

Session-related information can help analysts understand repeated connections, authentication activity, and suspicious session behavior.

### Layer 4 — Transport Layer

The Transport Layer provides communication between applications running on different devices.

Its main responsibilities include:

- Segmentation and reassembly.
- Port addressing.
- Transport-level reliability when supported by the protocol.
- Flow control.
- Error recovery mechanisms.

**Main protocols:**

**TCP — Transmission Control Protocol**

- Connection-oriented.
- Reliable and ordered delivery.
- Uses acknowledgements.
- Retransmits missing data when necessary.

**UDP — User Datagram Protocol**

- Connectionless.
- No built-in delivery guarantee.
- No built-in retransmission or ordering.
- Lower protocol overhead.

**PDU (Protocol Data Unit):**

- TCP: Segment.
- UDP: Datagram.

**SOC Analyst relevance:**

An analyst examines:

- Source ports.
- Destination ports.
- TCP flags.
- Connection attempts.
- Unusual listening services.
- Repeated failed connections.

### Layer 3 — Network Layer

The Network Layer handles logical addressing and routing between networks.

Its responsibilities include:

- Logical IP addressing.
- Selecting routes.
- Forwarding packets between networks.

**Examples:**

- IPv4.
- IPv6.
- IP.
- ICMP.
- Routers.

**PDU:** Packet.

**SOC Analyst relevance:**

Analysts investigate:

- Source IP addresses.
- Destination IP addresses.
- Suspicious external connections.
- Unexpected communication between internal networks.
- Unusual routing behavior.

### Layer 2 — Data Link Layer

The Data Link Layer handles communication over a local network link.

Its responsibilities include:

- Framing.
- MAC addressing.
- Local frame delivery.
- Error detection.

**Examples:**

- Ethernet.
- Wi-Fi link-layer communication.
- MAC addressing.
- VLANs.

ARP is commonly described as operating between Layer 2 and Layer 3 because it connects IPv4 addressing with link-layer addressing.

**PDU:** Frame.

**SOC Analyst relevance:**

An analyst may investigate:

- Unexpected MAC address changes.
- ARP spoofing indicators.
- Duplicate IP address problems.
- Suspicious local network activity.

### Layer 1 — Physical Layer

The Physical Layer transmits raw bits through a physical or wireless medium.

It deals with:

- Electrical signals.
- Radio signals.
- Cables.
- Connectors.
- Physical transmission.

**Examples:**

- Ethernet cables.
- Fiber-optic cables.
- Wireless radio transmission.
- Network interface hardware.

**PDU:** Bits.

**SOC Analyst relevance:**

Physical security is important because unauthorized access to network equipment, cables, or devices can expose an organization's network.

## 4. Protocol Data Units (PDUs)

A Protocol Data Unit is the name given to the data unit handled at a particular layer.

| OSI Layer | PDU |
|---|---|
| Application | Data |
| Presentation | Data |
| Session | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

**Remember:**

- Data becomes a Segment or Datagram at the Transport Layer.
- It becomes a Packet at the Network Layer.
- It becomes a Frame at the Data Link Layer.
- It is transmitted as Bits at the Physical Layer.

## 5. TCP/IP Model

The TCP/IP model describes the networking architecture used by the Internet.

Unlike the seven-layer OSI model, the commonly taught TCP/IP model has four layers.

| TCP/IP Layer | Main Responsibility | Examples |
|---|---|---|
| Application | Application-level network services | HTTP, HTTPS, DNS, SMTP, SSH |
| Transport | End-to-end transport | TCP, UDP |
| Internet | Logical addressing and routing | IP, ICMP |
| Network Access | Local network communication and physical transmission | Ethernet, Wi-Fi |

### Layer 1 — Application

Provides network services to applications.

It combines the responsibilities commonly represented by OSI Layers 5, 6, and 7.

### Layer 2 — Transport

Provides communication between applications using TCP or UDP.

Corresponds to OSI Layer 4.

### Layer 3 — Internet

Handles IP addressing and routing between networks.

Corresponds to OSI Layer 3.

### Layer 4 — Network Access

Handles local network communication and transmission over the network medium.

Combines the responsibilities commonly represented by OSI Layers 1 and 2.

## 6. OSI vs TCP/IP Model

| OSI Model | TCP/IP Model |
|---|---|
| Seven layers | Four commonly taught layers |
| Conceptual reference model | Practical Internet networking architecture |
| Separates Session and Presentation | Includes them in Application |
| Separates Data Link and Physical | Combines them in Network Access |
| Useful for learning and troubleshooting | Used to describe real Internet communication |

### Layer Mapping

| OSI Layer | TCP/IP Layer |
|---|---|
| 7 — Application | Application |
| 6 — Presentation | Application |
| 5 — Session | Application |
| 4 — Transport | Transport |
| 3 — Network | Internet |
| 2 — Data Link | Network Access |
| 1 — Physical | Network Access |

## 7. Encapsulation and De-encapsulation

### What Is Encapsulation?

Encapsulation is the process of adding protocol information, usually in headers and sometimes trailers, as data moves down the network layers.

Consider a computer sending a web request.

**Step 1 — Application Layer**

The application creates data.

**Step 2 — Transport Layer**

TCP adds a header containing information such as source port, destination port, sequence number, acknowledgement number, and flags.

The resulting PDU is a TCP Segment.

**Step 3 — Network Layer**

IP adds a header containing source and destination IP addresses.

The resulting PDU is an IP Packet.

**Step 4 — Data Link Layer**

The link-layer protocol adds local addressing and other frame information.

The resulting PDU is a Frame.

**Step 5 — Physical Layer**

The frame is transmitted as bits over the network medium.

### Encapsulation Flow

Application Data → TCP Segment → IP Packet → Ethernet Frame → Bits

### What Is De-encapsulation?

De-encapsulation is the reverse process.

When the receiving device gets the bits:

1. The Physical Layer receives the transmission.
2. The Data Link Layer processes the frame.
3. The Network Layer processes the IP packet.
4. The Transport Layer processes the TCP segment or UDP datagram.
5. The Application Layer receives the application data.

## 8. Network Devices and Their Layers

| Device | Common OSI Layer | Function |
|---|---|---|
| Hub | Layer 1 | Repeats incoming signals |
| Repeater | Layer 1 | Regenerates signals |
| Switch | Layer 2 | Forwards frames using MAC addresses |
| Router | Layer 3 | Routes packets between IP networks |
| Firewall | Layers 3–4, or higher depending on type | Enforces traffic security rules |
| Application Gateway | Layer 7 | Understands application-level communication |

**Important:** Some modern devices operate across multiple layers. This table shows their commonly taught associations, not strict limitations.

## 9. OSI Model in Network Troubleshooting

The OSI model helps troubleshoot problems layer by layer.

| Layer | Example Problem | What to Check |
|---|---|---|
| 7 — Application | Website not loading | Application, HTTP response, DNS |
| 6 — Presentation | Encryption or format issue | TLS certificates, data encoding |
| 5 — Session | Session interruption | Session handling and authentication |
| 4 — Transport | Connection failure | TCP/UDP, ports, firewall rules |
| 3 — Network | Cannot reach another network | IP address, subnet, gateway, routing |
| 2 — Data Link | Local network communication failure | MAC address, switch, ARP |
| 1 — Physical | No network connection | Cable, Wi-Fi, interface, link status |

**Example:**

If a computer cannot access a website:

1. Check whether the network interface is connected.
2. Check its IP configuration.
3. Check whether the default gateway is reachable.
4. Check DNS resolution.
5. Check whether the required service port is reachable.
6. Investigate the application response.

This systematic approach prevents random troubleshooting.

## 10. Practical Wireshark Connection

Wireshark is a network protocol analyzer used to capture and inspect network packets.

It helps SOC Analysts understand what is happening during network communication.

### Useful Display Filters

Show IP traffic:

```text
ip
```

Show TCP traffic:

```text
tcp
```

Show UDP traffic:

```text
udp
```

Show DNS traffic:

```text
dns
```

Show HTTP traffic:

```text
http
```

Show ICMP traffic:

```text
icmp
```

Show traffic involving a particular IP:

```text
ip.addr == 192.168.1.10
```

Show TCP traffic using port 443:

```text
tcp.port == 443
```

### What to Inspect in a Packet

When selecting a packet in Wireshark, examine:

- Frame: Captured frame information.
- Ethernet II: Source and destination MAC addresses.
- Internet Protocol: Source and destination IP addresses.
- Transmission Control Protocol: Source port, destination port, and TCP flags.
- Application protocol: DNS, HTTP, TLS, or other decoded protocol information.

**Important:** Encrypted HTTPS application data is not normally readable as plain text without appropriate decryption information.

## 11. Why OSI and TCP/IP Models Matter in SOC

SOC Analysts use layered networking knowledge to investigate security events.

| Security Event | Relevant Layers |
|---|---|
| Suspicious HTTP request | Application |
| TLS certificate issue | Application / Presentation concepts |
| Port scanning | Transport |
| Suspicious IP communication | Network |
| ARP spoofing | Data Link / Network boundary |
| Unauthorized physical network access | Physical |

### Example Investigation

Suppose a SIEM alert reports unusual outbound TCP traffic.

An analyst can investigate:

1. **Network Layer:** Identify the source and destination IP addresses.
2. **Transport Layer:** Examine the TCP ports, flags, and connection behavior.
3. **Application Layer:** Identify the application protocol if visible.
4. **Endpoint evidence:** Correlate the connection with the process that generated it.
5. **Security decision:** Determine whether the activity is legitimate or suspicious using supporting evidence.

## 12. Key Takeaways

- The OSI model contains seven layers.
- The TCP/IP model is commonly represented using four layers.
- Each layer has a specific responsibility.
- PDUs change names as data moves through the layers.
- Encapsulation adds protocol information during transmission.
- De-encapsulation processes received data in reverse.
- The OSI model is useful for troubleshooting and security investigations.
- Wireshark helps analysts inspect network communication.

## 13. Learning Status

- [ ] Memorize all seven OSI layers.
- [ ] Understand the responsibility of each OSI layer.
- [ ] Understand the four TCP/IP layers.
- [ ] Explain OSI and TCP/IP layer mapping.
- [ ] Understand PDUs.
- [ ] Explain encapsulation and de-encapsulation.
- [ ] Identify common network devices and their layers.
- [ ] Apply OSI layers to troubleshooting.
- [ ] Inspect protocol layers in Wireshark.
