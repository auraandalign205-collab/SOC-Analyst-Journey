# IDS and IPS Analysis – Practical Lab

## 1. Lab Overview

**Topic:** Intrusion Detection System (IDS) and Intrusion Prevention System (IPS)  
**Category:** Networking Fundamentals – Week 02

**Tools and Concepts Studied:**
- IDS and IPS security concepts
- Snort
- Network traffic monitoring
- Security alert investigation

## 2. Objectives

- Understand the difference between IDS and IPS.
- Learn how intrusion detection and prevention work.
- Understand security alerts and detection errors.
- Identify suspicious network activities from a SOC perspective.

## 3. IDS Fundamentals

IDS stands for Intrusion Detection System.

An IDS monitors network traffic or system activity to identify suspicious behavior and generate alerts.

**Main functions:**
- Monitor network traffic.
- Detect suspicious patterns.
- Identify possible attacks.
- Generate security alerts.
- Help security analysts investigate incidents.

An IDS generally detects and alerts rather than directly blocking traffic.

## 4. IPS Fundamentals

IPS stands for Intrusion Prevention System.

An IPS monitors traffic and can automatically block or prevent suspicious activity according to its configured rules.

**Main functions:**
- Inspect network traffic.
- Detect malicious patterns.
- Block matching suspicious traffic.
- Prevent certain attacks before they reach protected systems.

An IPS is commonly deployed inline in the network traffic path.

## 5. IDS vs IPS Comparison

| Feature | IDS | IPS |
|---|---|---|
| Full Form | Intrusion Detection System | Intrusion Prevention System |
| Main Purpose | Detect suspicious activity | Detect and prevent suspicious activity |
| Alerts | Yes | Yes |
| Automatic Blocking | Normally no | Yes, when configured |
| Deployment | Often monitoring-based | Commonly inline |
| Main Role | Detection | Detection and prevention |

## 6. Important Detection Concepts

### 6.1 True Positive

A true positive occurs when a security system correctly identifies malicious activity.

### 6.2 False Positive

A false positive occurs when legitimate activity is incorrectly identified as malicious.

### 6.3 True Negative

A true negative occurs when legitimate activity is correctly identified as normal.

### 6.4 False Negative

A false negative occurs when malicious activity is not detected by the security system.

| Detection Result | Meaning |
|---|---|
| True Positive | Attack correctly detected |
| False Positive | Normal activity incorrectly flagged |
| True Negative | Normal activity correctly identified |
| False Negative | Attack missed by detection system |

## 7. Practical Security Scenarios

The following scenarios were studied through security exercises and quizzes:

| Scenario | Correct Interpretation |
|---|---|
| IDS detects a port scan | Generates an alert |
| IDS alert does not block traffic | Detection and alerting role |
| Authorized testing incorrectly flagged | False Positive |
| Real attacker activity missed | False Negative |
| Security system must detect and block | IPS |

These scenarios helped explain how security monitoring systems behave during investigations.

## 8. Snort Overview

Snort is an open-source network intrusion detection and prevention system.

It can analyze network traffic and use configured rules to identify suspicious patterns.

Common capabilities include:
- Packet inspection.
- Rule-based traffic detection.
- Security alert generation.
- Intrusion prevention when deployed in an appropriate inline configuration.

**Note:** Snort was studied conceptually in this module; a Snort installation and live traffic detection lab was not completed.

## 9. SOC Analyst Relevance

IDS and IPS knowledge helps SOC Analysts:

- Investigate intrusion alerts.
- Identify suspicious traffic patterns.
- Analyze potential port scans.
- Distinguish legitimate testing from malicious activity.
- Investigate false positives.
- Identify possible false negatives.
- Correlate IDS/IPS alerts with firewall and endpoint logs.

An alert should always be investigated with supporting evidence before concluding that an attack occurred.

## 10. Key Learning Points

1. IDS detects suspicious activity and generates alerts.
2. IPS can detect and block suspicious activity.
3. False positives are legitimate activities incorrectly flagged.
4. False negatives are malicious activities that go undetected.
5. Snort is an open-source IDS/IPS tool.
6. Detection alerts require investigation and validation.

## 11. Conclusion

This module introduced intrusion detection and prevention systems and their role in network security.

The differences between IDS and IPS, detection errors, and Snort capabilities were studied.

These concepts are important for SOC Analysts who monitor security alerts and investigate suspicious network activity.
