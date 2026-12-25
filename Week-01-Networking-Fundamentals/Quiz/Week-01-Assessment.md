# Week 01 Assessment – Networking Fundamentals

## SOC Analyst Learning Journey

| Field | Details |
|---|---|
| Module | Week 01 – Networking Fundamentals |
| Assessment Type | Knowledge and Practical Assessment |
| Topics | Networking, OSI, TCP/IP, IPv4, IPv6, Subnetting, TCP, UDP, MAC, Network Devices and TTL |
| Total Questions | 40 |
| Difficulty | Beginner to Intermediate |

---

## Assessment Instructions

1. Attempt all questions independently.
2. Do not use the answer key while attempting the assessment.
3. Read each question carefully.
4. For subnetting questions, show your calculations.
5. For practical scenarios, explain your investigation steps.
6. Record your score after checking your answers.

## Section 1 – Multiple Choice Questions (20 Marks)

**Select only one correct answer for each question.**

### Q1. What is a computer network?

A. A collection of connected devices that communicate with each other.

B. A program used to edit files.

C. A computer operating system.

D. A type of database.

### Q2. Which OSI layer is responsible for logical addressing and routing?

A. Physical Layer

B. Data Link Layer

C. Network Layer

D. Application Layer

### Q3. Which protocol provides reliable, connection-oriented communication?

A. UDP

B. TCP

C. ICMP

D. ARP

### Q4. What is the correct order of the TCP three-way handshake?

A. ACK → SYN → FIN

B. SYN → SYN-ACK → ACK

C. FIN → ACK → SYN

D. SYN-ACK → FIN → ACK

### Q5. Which port is commonly used by HTTPS?

A. 21

B. 22

C. 80

D. 443

### Q6. What is the length of an IPv4 address?

A. 16 bits

B. 32 bits

C. 48 bits

D. 128 bits

### Q7. How many usable host addresses are normally available in a /24 IPv4 subnet?

A. 128

B. 254

C. 256

D. 512

### Q8. Which address is a private IPv4 address?

A. 8.8.8.8

B. 1.1.1.1

C. 192.168.1.10

D. 142.250.202.46

### Q9. What is the length of an IPv6 address?

A. 32 bits

B. 48 bits

C. 64 bits

D. 128 bits

### Q10. Which IPv6 address represents loopback?

A. `::1`

B. `::`

C. `fe80::1`

D. `2001:db8::1`

### Q11. What is the full form of MAC?

A. Media Access Control

B. Machine Address Connection

C. Main Access Communication

D. Media Application Control

### Q12. Which device primarily forwards frames using MAC addresses?

A. Router

B. Switch

C. Modem

D. Repeater

### Q13. Which device connects different IP networks?

A. Hub

B. Switch

C. Router

D. Repeater

### Q14. What does TTL stand for?

A. Transfer Time Limit

B. Time To Live

C. Total Transmission Length

D. Transport Type Layer

### Q15. What happens when an IPv4 packet's TTL reaches zero?

A. It is forwarded normally.

B. It is converted into IPv6.

C. It is discarded by the router.

D. Its source IP changes automatically.

### Q16. Which protocol translates an IPv4 address into a MAC address on a local network?

A. DNS

B. ARP

C. DHCP

D. FTP

### Q17. Which transport protocol does not establish a connection before sending data?

A. TCP

B. UDP

C. SSH

D. HTTPS

### Q18. Which Wireshark display filter shows TCP traffic?

A. `dns`

B. `icmp`

C. `tcp`

D. `arp`

### Q19. What does TCP FIN generally indicate?

A. Connection establishment request.

B. A request to close the sending direction of a TCP connection.

C. A DNS response.

D. An IP address change.

### Q20. Which protocol is commonly used to test network reachability with the ping command?

A. ICMP

B. FTP

C. SMTP

D. SSH

---

## Section 2 – Short Answer Questions (10 Marks)

**Answer each question in 2–4 sentences.**

### Q21. What is the difference between an IP address and a MAC address?

### Q22. Explain the purpose of the OSI model.

### Q23. What is the difference between TCP and UDP?

### Q24. What is subnetting, and why is it useful?

### Q25. Explain the TCP three-way handshake.

### Q26. What is the difference between a hub and a switch?

### Q27. What is the purpose of a router?

### Q28. What is the difference between IPv4 and IPv6?

### Q29. Explain how TTL works in IPv4.

### Q30. Why is HTTPS traffic not normally readable as plain text in Wireshark?

---

## Section 3 – Subnetting Problems (5 Marks)

**Show your calculations and write the complete answers.**

### Q31. Calculate the following for `192.168.10.77/26`:

- Subnet mask
- Network address
- First usable IP
- Last usable IP
- Broadcast address
- Total addresses
- Usable host addresses

### Q32. Calculate the following for `192.168.20.150/25`:

- Subnet mask
- Network address
- First usable IP
- Last usable IP
- Broadcast address

### Q33. Calculate the following for `192.168.50.35/28`:

- Network address
- First usable IP
- Last usable IP
- Broadcast address
- Usable host addresses

### Q34. Calculate the following for `10.0.5.200/29`:

- Network address
- First usable IP
- Last usable IP
- Broadcast address
- Total addresses

### Q35. A network administrator needs a subnet that supports at least 50 usable hosts.

Which prefix length should be selected from the following options?

A. /26

B. /27

C. /28

D. /29

Explain your answer.

---

## Section 4 – Practical SOC Scenarios (5 Marks)

**Answer each scenario with your investigation approach.**

### Q36. Unknown External Connection

A workstation is communicating with an unfamiliar external IP address over TCP port 443.

As a SOC Analyst, what information would you inspect in Wireshark before deciding whether the connection is suspicious?

### Q37. Unusual TCP SYN Activity

You observe a large number of TCP SYN packets coming from one source IP address.

- What could this behaviour indicate?
- Which Wireshark filter could help investigate it?
- What additional evidence would you collect?

### Q38. DNS Investigation

A workstation repeatedly sends DNS queries to an unfamiliar domain.

- Which protocol and port would you inspect?
- Which Wireshark filter would you use?
- What suspicious behaviour might require further investigation?

### Q39. Network Connectivity Problem

A user reports that they cannot access the internet.

Explain how you would use the following commands to investigate:

```bash
ipconfig
ping
tracert
```

### Q40. Encrypted HTTPS Traffic

You capture HTTPS traffic in Wireshark, but the application data is unreadable.

- Why is the data unreadable?
- Which packet metadata can still be investigated?
- Why is this information useful to a SOC Analyst?

---

## Assessment Tracking

| Section | Questions | Marks |
|---|---:|---:|
| Section 1 – MCQs | 20 | 20 |
| Section 2 – Short Answers | 10 | 10 |
| Section 3 – Subnetting | 5 | 5 |
| Section 4 – Practical Scenarios | 5 | 5 |
| **Total** | **40** | **40** |

## Personal Assessment Record

Complete this section after checking your answers.

- Date Attempted:
- MCQ Score:
- Short Answer Score:
- Subnetting Score:
- Practical Scenario Score:
- Total Score:
- Percentage:
- Topics Requiring Revision:

## Completion Checklist

- [ ] Attempted all 20 MCQs.
- [ ] Completed all 10 short questions.
- [ ] Solved all 5 subnetting problems.
- [ ] Answered all 5 SOC scenarios.
- [ ] Reviewed incorrect answers.
- [ ] Revised weak topics.

---

**Learning Track:** SOC Analyst Journey  
**Module:** Week 01 – Networking Fundamentals  
**Assessment Status:** Pending Attempt
