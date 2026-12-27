# NAT and Firewall Analysis – Practical Lab

## 1. Lab Overview

**Topic:** Network Address Translation (NAT) and Firewall Analysis  
**Category:** Networking Fundamentals – Week 02

**Tools Used:**
- Windows Command Prompt
- Windows PowerShell
- Windows Defender Firewall
- Wireshark

## 2. Objectives

- Understand how NAT translates private IP addresses.
- Identify common private and public IPv4 addresses.
- Understand firewall profiles, rules, and traffic directions.
- Configure Windows Firewall logging.
- Observe dropped network traffic in firewall logs.

## 3. Network Address Translation (NAT)

NAT stands for Network Address Translation.

It translates IP addresses as traffic moves between networks. A common example is a home router translating private device addresses to a public IP address for internet access.

### 3.1 Private IPv4 Address Ranges

| Range | Private Address Space |
|---|---|
| Class A private range | 10.0.0.0 – 10.255.255.255 |
| Class B private range | 172.16.0.0 – 172.31.255.255 |
| Class C private range | 192.168.0.0 – 192.168.255.255 |

Example:
- `192.168.100.22` – Private client address.
- `192.168.100.1` – Local network gateway.
- `8.8.8.8` – Public IP address.

### 3.2 Types of NAT

| Type | Description |
|---|---|
| Static NAT | Maps one private IP to one fixed public IP |
| Dynamic NAT | Maps private IPs using a pool of public IPs |
| PAT | Allows multiple private devices to share one public IP using port numbers |

PAT is commonly used in home and office networks.

## 4. Windows Firewall Fundamentals

A firewall monitors and controls network traffic based on security rules.

### 4.1 Traffic Directions

- **Inbound:** Traffic entering a device or network.
- **Outbound:** Traffic leaving a device or network.

### 4.2 Firewall Actions

| Action | Meaning |
|---|---|
| Allow | Permits matching traffic |
| Block | Blocks matching traffic |
| Default Deny | Blocks traffic unless explicitly allowed |
| Default Allow | Allows traffic unless explicitly blocked |

### 4.3 Windows Firewall Profiles

Windows Firewall provides three main profiles:

| Profile | Usage |
|---|---|
| Domain | Domain-connected networks |
| Private | Trusted private networks |
| Public | Public or untrusted networks |

### 4.4 Stateful and Stateless Firewalls

- **Stateful Firewall:** Tracks connection state and context.
- **Stateless Firewall:** Examines packets independently against configured rules.

## 5. Practical Lab 1 – Inspect Firewall Profiles

### Command

```cmd
netsh advfirewall show allprofiles
```

**Purpose:** Displays Windows Firewall status and policies for Domain, Private, and Public profiles.

**Observation:** The Private and Public firewall profiles were enabled. Their policies showed inbound blocking and outbound allowing by default.

## 6. Practical Lab 2 – Inspect Firewall Rules

### Command

```cmd
netsh advfirewall firewall show rule name=all
```

**Purpose:** Displays configured Windows Firewall rules.

**Observed Examples:**

| Application | Direction | Protocol | Action |
|---|---|---|---|
| Microsoft Teams | Inbound | UDP/TCP | Block |
| Python | Inbound | UDP/TCP | Block |
| Node.js | Inbound | UDP/TCP | Allow |
| Chrome mDNS | Inbound | UDP 5353 | Allow |

These were examples from the firewall rules displayed on the Windows system.

## 7. Practical Lab 3 – Firewall Logging

### 7.1 Enable Dropped Connection Logging

The following command enabled dropped connection logging for the Private profile:

```cmd
netsh advfirewall set privateprofile logging droppedconnections enable
```

### 7.2 Create a Temporary Test Block Rule

The following command created a temporary outbound TCP block rule:

```cmd
netsh advfirewall firewall add rule name="SOC-Lab-Block-Test" dir=out action=block protocol=TCP remoteip=203.0.113.10 remoteport=65000
```

The address `203.0.113.10` belongs to a documentation-only IPv4 range and was used as a lab test destination.

### 7.3 Test the Connection

```powershell
Test-NetConnection 203.0.113.10 -Port 65000 -InformationLevel Quiet
```

**Observed Result:**

```text
False
```

The connection test failed. This result alone does not prove that the firewall blocked the connection; the firewall log was checked for additional evidence.

### 7.4 Verify the Firewall Log

The log contained the following DROP entry:

```text
2026-12-26 22:36:48 DROP TCP 192.168.100.22 203.0.113.10 51602 65000 ... SEND
```

**Analysis:**

- Source IP: `192.168.100.22`
- Destination IP: `203.0.113.10`
- Protocol: TCP
- Source Port: `51602`
- Destination Port: `65000`
- Action: DROP

This entry confirmed that the test traffic was recorded as dropped by Windows Firewall.

### 7.5 Remove the Temporary Rule

After completing the test, the temporary rule was removed:

```cmd
netsh advfirewall firewall delete rule name="SOC-Lab-Block-Test"
```

The rule was checked to confirm its removal.

The Private profile's dropped-connection logging setting was restored to its original disabled state:

```cmd
netsh advfirewall set privateprofile logging droppedconnections disable
```

The firewall remained enabled.

## 8. Important Network Ports

| Service | Default Port |
|---|---:|
| DNS | 53 |
| HTTP | 80 |
| HTTPS | 443 |
| RDP | 3389 |
| SSH | 22 |

## 9. SOC Analyst Relevance

NAT and firewall analysis are important for investigating:

- Unauthorized network connections.
- Blocked inbound or outbound traffic.
- Suspicious port scanning activity.
- Unexpected firewall rule changes.
- Possible lateral movement.
- Communication between internal devices and external destinations.

A SOC Analyst should correlate firewall logs with endpoint and network evidence before deciding whether activity is malicious.

## 10. Key Learning Points

1. NAT translates IP addresses between networks.
2. PAT allows multiple private devices to share a public IP.
3. Firewalls control traffic using configured rules.
4. Inbound traffic enters; outbound traffic leaves.
5. Windows Firewall has Domain, Private, and Public profiles.
6. Stateful firewalls track connection state.
7. Firewall logs provide evidence of allowed or dropped traffic.
8. Temporary lab rules should be removed after testing.

## 11. Conclusion

This lab covered NAT fundamentals and Windows Firewall inspection.

A temporary outbound block rule was created, tested, and verified through the firewall DROP log. The temporary rule was then removed and the original logging setting restored.

This practical exercise demonstrated how firewall logs can help SOC Analysts investigate and validate network traffic decisions.
