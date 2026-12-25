# 03 — TCP, UDP and Three-Way Handshake

## 1. Introduction to Transport Layer Protocols

The Transport Layer is responsible for communication between applications running on different devices.

Two major Transport Layer protocols are:

- TCP — Transmission Control Protocol
- UDP — User Datagram Protocol

Both protocols allow applications to exchange data, but they handle communication differently.

## 2. TCP — Transmission Control Protocol

TCP is a connection-oriented transport protocol that provides reliable and ordered data delivery.

Before exchanging application data, TCP normally establishes a connection between the communicating endpoints.

### Main Features of TCP

- Connection-oriented communication.
- Reliable data delivery.
- Ordered data delivery.
- Acknowledgements (ACKs).
- Retransmission of lost data.
- Flow control.
- Error detection.

### How TCP Works

1. The sender establishes a connection with the receiver.
2. Data is divided into TCP segments.
3. The receiver acknowledges received data.
4. Missing data can be retransmitted.
5. Data is delivered to the application in the correct order.

**Example:** When downloading a file, TCP helps ensure that the data is received reliably and in the correct order.

### Common Applications Using TCP

- HTTPS
- HTTP/1.1 and HTTP/2
- SSH
- SMTP
- FTP
- Remote Desktop Protocol (RDP)

## 3. UDP — User Datagram Protocol

UDP is a connectionless transport protocol that sends datagrams without establishing a connection first.

UDP does not provide built-in acknowledgements, retransmission, or ordered delivery.

### Main Features of UDP

- Connectionless communication.
- Low protocol overhead.
- No built-in delivery guarantee.
- No built-in retransmission.
- No built-in ordering guarantee.
- Suitable for applications that prioritize low latency.

### How UDP Works

1. The sender prepares a UDP datagram.
2. The datagram is sent toward the destination.
3. The receiver processes it if it arrives.
4. UDP itself does not guarantee delivery or ordering.

**Example:** A real-time voice or video application may use UDP because receiving current data quickly can be more important than retransmitting delayed data.

### Common Applications Using UDP

- DNS queries (commonly).
- DHCP.
- NTP.
- VoIP.
- Real-time communication.
- QUIC and HTTP/3.

*Note: Some applications can use TCP or UDP depending on the protocol version and implementation.*

## 4. TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Full Form | Transmission Control Protocol | User Datagram Protocol |
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable transport | No built-in delivery guarantee |
| Ordering | Maintains byte-stream order | No built-in ordering |
| Acknowledgements | Yes | No transport-level ACKs |
| Retransmission | Supported | Not built in |
| Protocol Overhead | Higher | Lower |
| Data Unit | Segment | Datagram |
| Common Uses | HTTPS, SSH, SMTP | DNS, DHCP, VoIP |

### Important Concept

TCP is not automatically more secure than UDP.

Reliability and security are different concepts. Both TCP and UDP traffic can carry legitimate or malicious communication.

## 5. Port Numbers

A port number identifies an application service endpoint on a device.

TCP and UDP use separate port-number spaces.

Port numbers range from 0 to 65535.

### Port Number Categories

| Range | Category | Description |
|---|---|---|
| 0–1023 | Well-known ports | Common standard services |
| 1024–49151 | Registered ports | Registered application services |
| 49152–65535 | Dynamic / Private ports | Commonly used for temporary client ports |

### Common TCP and UDP Ports

| Port | Protocol / Service | Common Transport |
|---|---|---|
| 21 | FTP | TCP |
| 22 | SSH | TCP |
| 23 | Telnet | TCP |
| 25 | SMTP | TCP |
| 53 | DNS | UDP and TCP |
| 67 | DHCP Server | UDP |
| 68 | DHCP Client | UDP |
| 80 | HTTP | TCP |
| 110 | POP3 | TCP |
| 123 | NTP | UDP |
| 143 | IMAP | TCP |
| 443 | HTTPS | TCP; HTTP/3 uses UDP |
| 445 | SMB | TCP |
| 3389 | RDP | TCP and UDP |

**SOC relevance:** Analysts examine ports to understand which services are communicating and whether connections are expected.

## 6. TCP Three-Way Handshake

The TCP three-way handshake is the process used to establish a TCP connection.

It consists of three steps:

1. SYN
2. SYN-ACK
3. ACK

### Step 1 — SYN (Synchronize)

The client sends a SYN packet to the server.

It requests the establishment of a TCP connection and communicates its initial sequence number.

### Step 2 — SYN-ACK (Synchronize-Acknowledge)

The server responds with SYN-ACK.

It acknowledges the client's SYN and sends its own initial sequence number.

### Step 3 — ACK (Acknowledge)

The client sends an ACK to acknowledge the server's SYN.

The TCP connection is now established.

### Three-Way Handshake Summary

| Step | Sender | Packet |
|---|---|---|
| 1 | Client → Server | SYN |
| 2 | Server → Client | SYN-ACK |
| 3 | Client → Server | ACK |

### Sequence Number Example

Assume:

- Client initial sequence number = 1000.
- Server initial sequence number = 5000.

**Step 1:**

Client sends SYN with sequence number 1000.

**Step 2:**

Server sends SYN-ACK with sequence number 5000 and acknowledgement number 1001.

**Step 3:**

Client sends ACK with acknowledgement number 5001.

The acknowledgement number indicates the next sequence number expected.

## 7. TCP Flags

TCP flags are control bits in the TCP header that help manage connection behavior.

| Flag | Full Form | Purpose |
|---|---|---|
| SYN | Synchronize | Initiates a TCP connection |
| ACK | Acknowledgement | Acknowledges received data or connection information |
| FIN | Finish | Indicates that a sender has finished sending data |
| RST | Reset | Resets or aborts a connection |
| PSH | Push | Requests prompt delivery of buffered data to the receiving application |
| URG | Urgent | Indicates that the urgent pointer field is significant |

### Important Flag Combinations

- SYN: Connection initiation.
- SYN + ACK: Server acknowledges the connection request.
- ACK: Acknowledgement.
- FIN + ACK: Common during graceful connection termination.
- RST: Connection reset.

## 8. TCP Connection Termination

TCP normally uses a four-step exchange to close a connection gracefully.

1. One endpoint sends FIN.
2. The other endpoint acknowledges with ACK.
3. The other endpoint sends its own FIN when ready.
4. The first endpoint acknowledges with ACK.

This is commonly called the TCP four-way termination process.

### FIN vs RST

| FIN | RST |
|---|---|
| Graceful connection termination | Abrupt connection reset |
| Allows orderly shutdown | Aborts or rejects communication |
| Common during normal closure | Can occur when a connection is refused or unexpectedly terminated |

## 9. TCP States

TCP connections move through different states.

| State | Meaning |
|---|---|
| LISTEN | Waiting for incoming connection requests |
| SYN-SENT | SYN has been sent; waiting for a response |
| SYN-RECEIVED | SYN received and SYN-ACK sent |
| ESTABLISHED | Connection is established |
| FIN-WAIT-1 | FIN sent; waiting for acknowledgement |
| FIN-WAIT-2 | FIN acknowledged; waiting for peer's FIN |
| TIME-WAIT | Waiting before fully releasing connection state |
| CLOSE-WAIT | Remote endpoint has closed; local application has not completed closure |
| LAST-ACK | Waiting for acknowledgement of the final FIN |
| CLOSED | No active connection state |

**SOC relevance:** Unusual connection states or large numbers of half-open connections may require investigation.

## 10. Common TCP Security Indicators

### 10.1 SYN Flood

A SYN flood is a denial-of-service attack that attempts to exhaust server resources by sending many TCP SYN requests without completing the handshake.

Possible indicators:

- Large numbers of incoming SYN packets.
- Many incomplete connection attempts.
- Unusually high numbers of half-open connections.
- Increased connection resource usage.

### 10.2 Port Scanning

Port scanning is the process of checking network ports to identify available services.

Possible indicators:

- One source contacting many destination ports.
- Repeated SYN packets.
- Connections to sequential port numbers.
- Repeated connection attempts with no completed sessions.

A port scan may be legitimate administrative activity, so context and authorization must be checked.

### 10.3 Unexpected RST Packets

Large or unusual patterns of TCP RST packets may indicate:

- Rejected connections.
- Application or service problems.
- Firewall behavior.
- Connection interruptions.
- Potentially suspicious network activity.

RST packets alone do not prove an attack.

## 11. Practical Wireshark Analysis

Wireshark is a network protocol analyzer that allows analysts to inspect captured packets.

### Filter 1 — Show TCP Traffic

```text
tcp
```

Displays TCP packets.

### Filter 2 — Show UDP Traffic

```text
udp
```

Displays UDP packets.

### Filter 3 — Find Initial SYN Packets

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Displays TCP SYN packets where ACK is not set.

### Filter 4 — Show SYN-ACK Packets

```text
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

Displays SYN-ACK packets.

### Filter 5 — Show RST Packets

```text
tcp.flags.reset == 1
```

Displays TCP reset packets.

### Filter 6 — Show FIN Packets

```text
tcp.flags.fin == 1
```

Displays TCP FIN packets.

### Filter 7 — Show Traffic on Port 443

```text
tcp.port == 443
```

Displays TCP packets involving port 443.

### Filter 8 — Show Traffic for One IP Address

```text
ip.addr == 192.168.1.10
```

Replace the example address with the IP address you want to investigate.

### What to Inspect

When analyzing a TCP connection, examine:

- Source IP address.
- Destination IP address.
- Source port.
- Destination port.
- SYN, ACK, FIN, and RST flags.
- Sequence number.
- Acknowledgement number.
- Connection state and packet sequence.

**Important:** A single SYN packet does not prove a successful connection. To confirm a normal handshake, inspect the matching SYN, SYN-ACK, and final ACK packets.

## 12. Windows Practical Commands

### Display Active Connections

```powershell
netstat -ano
```

Shows active connections, listening ports, and process IDs.

### Display Listening Ports

```powershell
netstat -ano | findstr LISTENING
```

Filters for listening TCP endpoints.

### Test a TCP Port

```powershell
Test-NetConnection example.com -Port 443
```

Tests TCP connectivity to port 443.

### Identify a Process by PID

```powershell
tasklist /FI "PID eq 1234"
```

Replace `1234` with the actual process ID.

## 13. TCP and UDP in SOC Investigations

When investigating network alerts, an analyst should ask:

1. Which device initiated the communication?
2. What is the destination IP address?
3. Which source and destination ports were used?
4. Was TCP or UDP used?
5. Was the TCP handshake completed?
6. Were there repeated failed connection attempts?
7. Is the destination expected for that device?
8. Does endpoint or firewall evidence support the activity?

### Example Investigation

An alert reports that one internal computer is sending SYN packets to many destination ports on a server.

An analyst should:

- Identify the source and destination devices.
- Review the number and range of ports contacted.
- Check whether connections were established.
- Review firewall and endpoint logs.
- Determine whether the activity was authorized scanning or suspicious reconnaissance.

## 14. Key Takeaways

- TCP is connection-oriented and provides reliable, ordered delivery.
- UDP is connectionless and does not guarantee delivery or ordering.
- Ports identify application service endpoints.
- TCP normally establishes connections through SYN, SYN-ACK, and ACK.
- FIN supports graceful connection termination.
- RST resets a connection.
- SYN floods and port scanning can produce suspicious TCP patterns.
- Wireshark helps analysts inspect TCP flags and connection behavior.
- Network activity must be investigated in context before classifying it as malicious.

## 15. Learning Status

- [ ] Explain TCP and its main features.
- [ ] Explain UDP and its main features.
- [ ] Compare TCP and UDP.
- [ ] Understand port numbers and their ranges.
- [ ] Memorize the TCP three-way handshake.
- [ ] Identify common TCP flags.
- [ ] Explain TCP connection termination.
- [ ] Understand common TCP states.
- [ ] Recognize possible SYN flood and port scanning indicators.
- [ ] Apply TCP and UDP Wireshark filters.
- [ ] Investigate network connections using Windows commands.
