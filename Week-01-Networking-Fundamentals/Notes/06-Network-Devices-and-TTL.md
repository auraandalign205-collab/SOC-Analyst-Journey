# 06 — Network Devices and TTL

## 1. Introduction

Network devices are hardware or software components that allow computers and other systems to communicate.

Different network devices perform different functions, such as:

- Connecting devices.
- Forwarding network traffic.
- Routing packets.
- Controlling network access.
- Extending network connectivity.
- Monitoring and filtering communication.

Understanding network devices helps SOC Analysts investigate network traffic and identify suspicious communication paths.

## 2. Hub

A hub is a basic networking device that operates at the Physical Layer (Layer 1) of the OSI model.

It receives incoming signals and repeats them to all other connected ports.

### How a Hub Works

1. A device sends data to the hub.
2. The hub receives the signal.
3. The hub repeats the signal to its other ports.
4. All connected devices receive the signal, but only the intended recipient processes the data.

### Characteristics

- Operates at Layer 1.
- Does not examine MAC addresses.
- Does not intelligently select a destination port.
- Shares available bandwidth among connected devices.
- Creates one collision domain in traditional Ethernet hub environments.

### Security Consideration

Because traffic is repeated to multiple ports, hubs can expose network traffic to unintended devices.

Modern switched networks have largely replaced traditional hubs.

## 3. Switch

A network switch commonly operates at the Data Link Layer (Layer 2).

It forwards Ethernet frames using MAC addresses.

### How a Switch Works

A switch learns which MAC addresses are reachable through its ports.

It maintains a MAC address table, also called a CAM table.

When a frame arrives:

1. The switch reads the source MAC address.
2. It learns or updates the source MAC-to-port association.
3. It checks the destination MAC address.
4. If the destination is known, it forwards the frame through the appropriate port.
5. If the destination is unknown, it generally floods the frame within the applicable VLAN, excluding the incoming port.
6. Broadcast frames are forwarded within the applicable VLAN.

### Characteristics

- Commonly operates at Layer 2.
- Uses MAC addresses.
- Maintains a MAC address table.
- Separates collision domains per switch port.
- Supports VLANs on managed switches.

### Security Considerations

Possible switch-related security concerns include:

- MAC flooding.
- Unauthorized devices connecting to switch ports.
- VLAN misconfiguration.
- Unauthorized access between network segments.
- Rogue devices.

## 4. Router

A router operates at the Network Layer (Layer 3).

It connects different IP networks and forwards packets using destination IP addresses.

### How a Router Works

1. A router receives an IP packet.
2. It examines the destination IP address.
3. It checks its routing table.
4. It selects an appropriate next hop or outgoing interface.
5. It forwards the packet toward the destination.

### Characteristics

- Uses IP addresses.
- Connects different networks.
- Maintains a routing table.
- Selects routes based on routing information.
- Decreases IPv4 TTL or IPv6 Hop Limit when forwarding packets.

### Example

A home router connects:

- A private home network.
- An Internet Service Provider (ISP) network.

It may also perform Network Address Translation (NAT).

### Security Considerations

SOC Analysts may investigate:

- Unexpected routes.
- Unauthorized routing changes.
- Suspicious traffic crossing network boundaries.
- Misconfigured access control rules.
- Unexpected outbound connections.

## 5. Bridge

A bridge is a networking device that connects two or more LAN segments at the Data Link Layer.

It forwards frames based on MAC addresses.

### Characteristics

- Operates at Layer 2.
- Learns MAC addresses.
- Filters and forwards frames.
- Connects network segments.

Modern switches perform similar functions and have largely replaced traditional standalone bridges.

## 6. Repeater

A repeater operates at the Physical Layer.

It regenerates or retransmits signals to extend the distance over which a network signal can travel.

### Characteristics

- Operates at Layer 1.
- Regenerates signals.
- Extends transmission distance.
- Does not make forwarding decisions based on IP or MAC addresses.

**Example:** A wireless range extender can help extend Wi-Fi coverage.

## 7. Gateway

A gateway connects different networks or systems and may translate between different protocols or communication systems.

In everyday IP networking, the term **default gateway** usually refers to the router or Layer 3 interface that a device uses to reach destinations outside its local subnet.

### Example

A computer has:

- IP address: `192.168.1.10`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.1.1`

When it communicates with an external network, it normally sends the packet to its default gateway.

### Security Consideration

An incorrect or malicious gateway configuration may redirect network traffic through an unauthorized device.

## 8. Wireless Access Point (WAP)

A Wireless Access Point provides wireless connectivity to a network.

It allows wireless devices to connect to a wired or otherwise connected network infrastructure.

### Characteristics

- Provides Wi-Fi connectivity.
- Allows wireless clients to join a network.
- Commonly bridges wireless clients into a LAN.
- Can support authentication and encryption settings.

### Security Considerations

SOC Analysts may investigate:

- Unauthorized access points.
- Rogue Wi-Fi networks.
- Weak wireless security settings.
- Unauthorized wireless clients.
- Suspicious wireless authentication activity.

## 9. Firewall

A firewall monitors and controls network traffic according to configured security rules.

It can allow, deny, or otherwise handle traffic based on its policy.

### Types of Firewalls

**Packet-Filtering Firewall**

Filters traffic using information such as IP addresses, protocols, and ports.

**Stateful Firewall**

Tracks connection state and makes decisions using connection information.

**Next-Generation Firewall (NGFW)**

May include advanced capabilities such as application awareness, intrusion prevention, and threat intelligence.

**Web Application Firewall (WAF)**

Protects web applications by inspecting HTTP and HTTPS application traffic.

### Security Relevance

A firewall helps organizations:

- Restrict unauthorized communication.
- Control inbound and outbound traffic.
- Limit access to network services.
- Enforce network segmentation.
- Investigate blocked or allowed connections.

## 10. Comparison of Network Devices

| Device | Common OSI Layer | Main Function |
|---|---|---|
| Hub | Layer 1 | Repeats signals |
| Repeater | Layer 1 | Regenerates signals |
| Switch | Layer 2 | Forwards frames using MAC addresses |
| Bridge | Layer 2 | Connects LAN segments |
| Router | Layer 3 | Routes packets between networks |
| Wireless Access Point | Layers 1–2 | Provides wireless network access |
| Firewall | Layers 3–7, depending on type | Enforces security policies |
| Gateway | Depends on implementation | Connects or translates between systems |

**Important:** These are common associations, not strict limits. Modern network devices can perform functions across multiple OSI layers.

## 11. What Is TTL?

TTL stands for **Time To Live**.

In IPv4, TTL is an 8-bit field in the IP header.

It helps prevent packets from circulating indefinitely due to routing loops.

Each router that forwards an IPv4 packet decreases its TTL by at least one.

When the TTL reaches zero, the packet is discarded.

The router may send an ICMP Time Exceeded message to the original sender.

### Example

Suppose a packet starts with TTL 64.

| Network Stage | TTL |
|---|---:|
| Sender transmits packet | 64 |
| After first router | 63 |
| After second router | 62 |
| After third router | 61 |
| After fourth router | 60 |

The TTL decreases as the packet passes through routers.

### Important IPv6 Difference

IPv6 uses a field called **Hop Limit** instead of TTL.

It performs a similar function: each forwarding router decreases the value by one.

## 12. Common Initial TTL Values

Different operating systems and devices often use different initial TTL values.

Common examples include:

| System / Device | Common Initial TTL |
|---|---:|
| Linux | 64 |
| Windows | 128 |
| Network equipment | 255 |

**Important:** These are common defaults, not guaranteed values.

An observed TTL cannot reliably identify an operating system by itself because:

- Packets may have passed through routers.
- Operating systems can use different settings.
- Network devices may modify traffic.
- Tunnels and network paths can affect observations.

TTL is a useful clue, not definitive evidence.

## 13. TTL and Traceroute

Traceroute is a network diagnostic technique that helps identify the routers or network hops along a path toward a destination.

It works by sending packets with progressively increasing TTL values.

### How It Works

1. The first probe is sent with TTL 1.
2. The first router decreases the TTL to zero.
3. The router may return an ICMP Time Exceeded message.
4. The next probe is sent with TTL 2.
5. The second router may return a Time Exceeded message.
6. The process continues until the destination is reached or the probing limit is met.

This allows the sender to discover intermediate network hops.

### Windows Command

```powershell
tracert example.com
```

### Linux Command

```bash
traceroute example.com
```

Some systems use different probe methods, and firewalls may block or limit responses. Therefore, not every hop is guaranteed to appear.

## 14. Practical Windows Commands

### Display Network Configuration

```powershell
ipconfig /all
```

Shows IP addresses, subnet masks, default gateways, DNS servers, and MAC addresses.

### Display Routing Table

```powershell
route print
```

Shows network routes used by the system.

### Display Active Connections

```powershell
netstat -ano
```

Shows active connections, listening ports, and process IDs.

### Trace a Network Path

```powershell
tracert 8.8.8.8
```

Displays the network path toward the destination.

### Test Network Connectivity

```powershell
ping 8.8.8.8
```

Sends ICMP Echo Requests and displays the responses received.

### Display Neighbor Information

```powershell
arp -a
```

Displays the local IPv4 ARP cache.

## 15. Network Devices and TTL in SOC Operations

Network device knowledge helps analysts understand where traffic travels and which security controls may inspect it.

### Example 1 — Unexpected Default Gateway

An endpoint suddenly uses an unfamiliar default gateway.

An analyst should investigate:

- Whether DHCP configuration changed.
- Whether an authorized router was replaced.
- Whether a rogue DHCP server is present.
- Whether traffic is being redirected.

### Example 2 — Suspicious Network Path

A system communicates with an unexpected external destination.

An analyst can use traceroute results, routing information, firewall logs, and endpoint telemetry to investigate the path.

### Example 3 — TTL Anomaly

A network monitoring system observes an unexpected TTL value.

The analyst should compare it with:

- The expected operating system.
- The known network path.
- Previous traffic from the same host.
- Other packet-header information.

An unusual TTL alone does not prove malicious activity.

## 16. Key Takeaways

- Hubs repeat signals to connected ports.
- Switches forward frames using MAC addresses.
- Routers forward packets using IP addresses.
- Bridges connect LAN segments.
- Repeaters regenerate signals.
- Wireless access points provide Wi-Fi connectivity.
- Firewalls enforce network security policies.
- A default gateway provides a path to external networks.
- IPv4 TTL limits packet lifetime through router hops.
- IPv6 uses Hop Limit.
- Traceroute helps identify intermediate network hops.
- SOC Analysts use routing, device, and TTL information during investigations.

## 17. Learning Status

- [ ] Explain how a hub works.
- [ ] Explain switch forwarding and MAC learning.
- [ ] Explain router functions.
- [ ] Understand bridges and repeaters.
- [ ] Understand wireless access points.
- [ ] Explain firewall types.
- [ ] Understand default gateways.
- [ ] Explain IPv4 TTL.
- [ ] Differentiate TTL and IPv6 Hop Limit.
- [ ] Understand common initial TTL values and their limitations.
- [ ] Explain how traceroute works.
- [ ] Practice Windows networking commands.
- [ ] Explain the SOC relevance of network devices and TTL.
