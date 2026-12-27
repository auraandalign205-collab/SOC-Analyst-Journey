# Proxy and VPN Analysis – Practical Lab

## 1. Lab Overview

**Topic:** Proxy Servers and Virtual Private Networks  
**Category:** Networking Fundamentals – Week 02

**Concepts Studied:**
- Forward Proxy
- Reverse Proxy
- Transparent Proxy
- VPN Tunneling
- Remote Access VPN
- Site-to-Site VPN
- VPN Security Logs

## 2. Objectives

- Understand how proxy servers work.
- Differentiate between forward and reverse proxies.
- Understand how VPNs protect network communication.
- Identify common VPN types and ports.
- Learn how SOC Analysts investigate proxy and VPN activity.

## 3. Proxy Server Fundamentals

A proxy server acts as an intermediary between a client and another server.

Instead of communicating directly with the destination, the client sends its request through the proxy.

### 3.1 Types of Proxy Servers

**Forward Proxy**

A forward proxy handles requests from internal clients to external servers.

Example: An organization uses a forward proxy to monitor and control employees' internet access.

**Reverse Proxy**

A reverse proxy receives incoming client requests and forwards them to backend servers.

Common purposes:
- Load balancing
- Hiding backend server addresses
- Centralized request handling

**Transparent Proxy**

A transparent proxy can intercept and forward traffic without requiring users to manually configure proxy settings.

## 4. Proxy Logs and HTTP Responses

Proxy logs may contain:

- Username
- Source IP address
- Destination domain
- Timestamp
- HTTP method
- Response status
- Allow or block action

### Important HTTP Status

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 301 | Redirect |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

A proxy returning HTTP 403 may indicate that access was denied by its filtering policy.

## 5. VPN Fundamentals

VPN stands for Virtual Private Network.

A VPN creates a protected communication tunnel between a device or network and a VPN endpoint.

Important VPN concepts:

- **Encryption:** Protects data from being read by unauthorized parties.
- **Tunneling:** Encapsulates network traffic for transmission.
- **Authentication:** Verifies the identity of users or devices.

## 6. Types of VPN

| VPN Type | Purpose |
|---|---|
| Remote Access VPN | Connects an individual remote user to an organization's network |
| Site-to-Site VPN | Connects two or more networks |
| SSL VPN | Uses TLS-based technology for secure remote access |

## 7. Common VPN Ports

| VPN Technology | Common Default Port |
|---|---|
| OpenVPN | UDP/TCP 1194 |
| WireGuard | UDP 51820 |
| IKEv2/IPsec | UDP 500 and 4500 |
| L2TP/IPsec | UDP 1701, 500 and 4500 |

Port usage can vary depending on configuration.

## 8. Proxy vs VPN Comparison

| Feature | Proxy | VPN |
|---|---|---|
| Main Purpose | Forward selected application requests | Protect configured network traffic |
| Encryption | Depends on proxy and connection protocol | Commonly uses an encrypted tunnel |
| Traffic Coverage | Often application-specific | Usually device or network-level |
| Common Use | Filtering and monitoring web access | Secure remote connectivity |

## 9. Practical Security Scenarios Studied

The following scenarios were studied through theory exercises and quizzes:

| Scenario | Correct Interpretation |
|---|---|
| Organization monitors employee internet requests | Forward Proxy |
| Reverse proxy distributes requests to backend servers | Load Balancing |
| Proxy returns HTTP 403 | Request denied |
| Transparent proxy | No manual user configuration required in typical deployment |
| Remote employee securely connects to office network | Remote Access VPN |
| Two office networks securely connect | Site-to-Site VPN |
| Unusual VPN login locations | Requires investigation |

## 10. SOC Analyst Relevance

Proxy and VPN monitoring helps SOC Analysts investigate:

- Suspicious web destinations.
- Repeated blocked access attempts.
- Unusual VPN login activity.
- Failed authentication attempts.
- Possible credential attacks.
- Unexpected remote access.
- Potential data exfiltration.

### Important VPN Log Fields

A SOC Analyst may investigate:

- Username
- Source IP address
- Login timestamp
- Authentication result
- Device information
- Connection duration
- VPN endpoint

An unusual location or login pattern is an investigation clue, not automatic proof of malicious activity.

## 11. Key Learning Points

1. A proxy acts as an intermediary.
2. Forward proxies handle client requests to external servers.
3. Reverse proxies handle incoming requests to backend services.
4. HTTP 403 means Forbidden.
5. VPN stands for Virtual Private Network.
6. VPNs commonly use encryption and tunneling.
7. Remote Access VPN connects individual users.
8. Site-to-Site VPN connects networks.
9. VPN logs help investigate suspicious remote access.

## 12. Conclusion

This module covered proxy server types, VPN technologies, common VPN ports, and security monitoring concepts.

The practical scenarios helped distinguish proxy behavior from VPN connectivity and understand how SOC Analysts investigate web access and remote login activity.
