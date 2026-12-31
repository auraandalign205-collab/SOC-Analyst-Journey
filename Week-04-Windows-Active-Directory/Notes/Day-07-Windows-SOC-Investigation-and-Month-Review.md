# Day 07 – Windows SOC Investigation and Month 1 Review

## 1. Introduction

A SOC Analyst investigates suspicious activities by collecting evidence from different sources and connecting the findings into a clear timeline.

Windows investigations often involve:

- Windows processes and services
- Registry activity
- PowerShell execution
- Active Directory authentication
- Windows Security Event Logs
- Sysmon telemetry
- Network connections and DNS activity

The objective is not simply to find one suspicious event. It is to understand what happened, how it happened, which account or system was involved, and whether the activity was malicious.

## 2. Windows SOC Investigation Mindset

A SOC Analyst should investigate using evidence rather than assumptions.

Remember these five questions:

1. **Who?** Which user or account was involved?
2. **What?** Which process, command, or activity occurred?
3. **When?** When did the activity happen?
4. **Where?** Which computer, file, Registry key, or network destination was involved?
5. **Why?** Was the activity legitimate, suspicious, or malicious?

A single event may be normal. Multiple related events can reveal suspicious behavior.

## 3. Important Windows Investigation Sources

| Evidence Source | What It Helps Investigate |
|---|---|
| Process information | Suspicious programs and parent-child relationships |
| Windows Services | Unexpected or modified services |
| Registry | Persistence and configuration changes |
| PowerShell logs | Commands and script execution |
| Security Event Logs | Logons, accounts, privileges and policy changes |
| Sysmon | Process, network, file and Registry activity |
| Network connections | Suspicious remote communication |
| DNS events | Domain lookups made by processes |

## 4. Step-by-Step Windows SOC Investigation

### Step 1: Identify Running Processes

PowerShell:

```powershell
Get-Process | Sort-Object CPU -Descending
```

Find process details:

```powershell
Get-CimInstance Win32_Process |
Select-Object ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine
```

Investigate:

- Unknown process names
- Processes running from unusual directories
- Suspicious command-line arguments
- Unexpected parent-child relationships
- Processes launched by Office applications or scripting tools

Example suspicious relationship:

```text
WINWORD.EXE
    └── powershell.exe
          └── suspicious-script.ps1
```

This relationship deserves investigation, but it is not proof of malware by itself.

### Step 2: Investigate Services

List services:

```powershell
Get-Service
```

Inspect service configuration:

```powershell
Get-CimInstance Win32_Service |
Select-Object Name, DisplayName, State, StartMode, StartName, PathName
```

Look for:

- Unknown services
- Unexpected automatic startup
- Unusual executable paths
- Services running under unexpected accounts
- Recently created or modified services

### Step 3: Investigate Registry Persistence

Important locations include:

```text
HKCU\Software\Microsoft\Windows\CurrentVersion\Run

HKLM\Software\Microsoft\Windows\CurrentVersion\Run

HKLM\Software\Microsoft\Windows\CurrentVersion\RunOnce

HKLM\System\CurrentControlSet\Services
```

Read a Run key:

```powershell
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"
```

Investigate suspicious executable paths and unexpected startup entries.

Do not delete Registry values during evidence collection. Preserve the original evidence and follow the approved response procedure.

### Step 4: Investigate PowerShell Activity

PowerShell can be used for legitimate administration and malicious execution.

Look for suspicious indicators:

```text
-EncodedCommand
-ExecutionPolicy Bypass
-WindowStyle Hidden
DownloadString
IEX
```

These indicators are not automatically malicious. Examine the full command, user, process ancestry, timestamps and surrounding events.

Check PowerShell-related events:

```powershell
Get-WinEvent -LogName "Microsoft-Windows-PowerShell/Operational" -MaxEvents 50
```

Important PowerShell Event IDs:

- 4103 – Module logging
- 4104 – Script block logging

Availability depends on the system's logging configuration.

Never execute an unknown or suspicious command simply to understand it. Analyze it safely as text.

### Step 5: Investigate Windows Logon Activity

Important Security Event IDs:

| Event ID | Meaning |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Logoff |
| 4647 | User-initiated logoff |
| 4672 | Special privileges assigned |
| 4720 | User account created |
| 4722 | User account enabled |
| 4724 | Password reset attempt |
| 4728 | Member added to a global security group |
| 4732 | Member added to a local security group |
| 1102 | Security audit log cleared |

Example:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624,4625
} -MaxEvents 50
```

Investigate:

- Account name
- Logon type
- Source workstation or IP, when recorded
- Timestamp
- Authentication details
- Related process and network activity

### Step 6: Investigate Sysmon Events

Sysmon provides detailed system telemetry.

Important Event IDs:

| Event ID | Meaning |
|---|---|
| 1 | Process creation |
| 3 | Network connection |
| 5 | Process termination |
| 7 | Image loaded |
| 10 | Process access |
| 11 | File created |
| 12–14 | Registry activity |
| 22 | DNS query |

Example:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 1
} -MaxEvents 20
```

For process creation, examine:

- Image
- CommandLine
- ParentImage
- ParentCommandLine
- User
- ProcessGuid
- ProcessId

For network activity, examine destination IP, destination port, process image and timestamp.

Remember: some Sysmon event types require specific configuration. An absent event does not prove that the activity never occurred.

### Step 7: Investigate Network Connections

Run:

```powershell
Get-NetTCPConnection
```

Include process IDs:

```powershell
Get-NetTCPConnection |
Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess
```

Map a process ID to its process:

```powershell
Get-Process -Id <PID>
```

Replace `<PID>` with the actual process ID.

Investigate:

- Unexpected external connections
- Unusual destination ports
- Unknown processes making network connections
- Repeated connections to unfamiliar destinations
- Connections that align with suspicious process execution

## 5. Correlation: Connecting the Evidence

Correlation means connecting related events from different sources.

Example investigation timeline:

| Order | Evidence | Possible Meaning |
|---|---|---|
| 1 | Security Event 4624 | Account successfully logged in |
| 2 | Sysmon Event 1 | A process was created |
| 3 | PowerShell Event 4104 | A script block was recorded |
| 4 | Sysmon Event 22 | A DNS query occurred |
| 5 | Sysmon Event 3 | A network connection was recorded |
| 6 | Registry Event 13 | A Registry value was modified |

This sequence can help an analyst understand a possible chain of activity.

Important: This is an illustrative example, not proof that every event belongs to the same incident. Verify timestamps, account names, process identifiers, hostnames and other available evidence.

## 6. Active Directory Investigation Review

Active Directory manages users, computers, groups and authentication in a Windows domain.

Important concepts:

- **Domain Controller (DC):** Authenticates domain users and manages domain services.
- **Domain:** A logical administrative boundary.
- **Organizational Unit (OU):** Organizes directory objects.
- **Group Policy (GPO):** Applies configuration and security settings.
- **Kerberos:** Common domain authentication protocol.
- **NTLM:** Another Windows authentication mechanism.

Important authentication events:

| Event ID | Meaning |
|---|---|
| 4768 | Kerberos TGT requested |
| 4769 | Kerberos service ticket requested |
| 4770 | Kerberos service ticket renewed |
| 4771 | Kerberos pre-authentication failed |
| 4776 | NTLM credential validation |

Investigate unusual authentication failures, unexpected account activity, suspicious service-ticket requests and unexpected privileged-group membership changes.

## 7. Example SOC Investigation Scenario

### Scenario: Suspicious PowerShell Execution

An alert reports that PowerShell executed with suspicious arguments.

A SOC Analyst should:

1. Identify the affected computer.
2. Identify the user account.
3. Review the PowerShell command line.
4. Check the parent process.
5. Review PowerShell Event IDs 4103 and 4104, if available.
6. Examine Sysmon Event ID 1.
7. Check related DNS and network events.
8. Review Registry and scheduled-task activity for possible persistence.
9. Build a timeline.
10. Document findings and recommend appropriate containment if malicious activity is confirmed.

### Evidence to Collect

- Hostname
- Username
- Process name and PID
- Parent process
- Command line
- File path
- Event IDs
- Timestamps
- Destination IP or domain
- Relevant Registry changes

## 8. Incident Documentation

A professional SOC investigation report should include:

### Incident Summary
A short description of the alert or suspicious activity.

### Affected Assets
- Hostname
- IP address
- User account

### Timeline
Record important events in chronological order.

### Evidence
Include event IDs, process details, command lines, file paths and relevant network indicators.

### Analysis
Explain what the evidence indicates and what remains uncertain.

### Impact
Describe the affected accounts, systems or resources, if established.

### Recommended Actions
Suggest evidence-based actions such as isolating an affected endpoint, disabling a compromised account or blocking a confirmed malicious indicator, following the organization's incident-response procedure.

### Conclusion
State whether the activity appears benign, suspicious or confirmed malicious, and explain the evidence supporting that assessment.

## 9. Evidence Preservation and Safe Investigation

A SOC Analyst must protect the integrity of evidence.

- Record timestamps and time zones.
- Preserve original event logs.
- Document commands and investigation actions.
- Avoid deleting files or Registry values during initial analysis.
- Avoid executing unknown scripts.
- Follow organizational authorization and incident-response procedures.
- Restrict access to sensitive investigation data.

## 10. Month 1 Complete Revision

### Week 01 – Networking Fundamentals

- OSI and TCP/IP models
- IP addressing and subnetting
- TCP handshake
- IPv4 and IPv6
- ARP and ICMP
- TTL and firewall fundamentals

### Week 02 – Networking and Security Tools

- DNS
- HTTP and HTTPS
- TLS basics
- DHCP and DORA
- Common ports and protocols
- Wireshark packet analysis
- Nmap basics
- Windows Firewall

### Week 03 – Linux Fundamentals

- Linux filesystem
- Users and permissions
- Processes and services
- Network connections
- Linux logs
- Cron and scheduled tasks
- Bash fundamentals
- SOC automation basics

### Week 04 – Windows, Active Directory and Event Logs

- Windows filesystem and processes
- Windows Registry
- PowerShell
- Active Directory
- Kerberos and NTLM
- Windows Security Event Logs
- Sysmon
- Windows SOC investigation

## 11. Important Event IDs to Remember

| Event ID | Key Meaning |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4672 | Special privileges |
| 4688 | Process creation, when auditing is enabled |
| 4720 | User account created |
| 4728 | Global group membership added |
| 4768 | Kerberos TGT request |
| 4769 | Kerberos service ticket request |
| 4776 | NTLM credential validation |
| 1102 | Security audit log cleared |
| Sysmon 1 | Process creation |
| Sysmon 3 | Network connection |
| Sysmon 11 | File created |
| Sysmon 13 | Registry value set |
| Sysmon 22 | DNS query |

## 12. Final Learning Outcome

After completing Month 1, a beginner SOC Analyst should be able to:

- Explain fundamental network communication.
- Recognize common network protocols and ports.
- Analyze basic traffic in Wireshark.
- Use basic Nmap commands responsibly.
- Navigate Linux and investigate processes, services and logs.
- Understand Windows processes, services and Registry locations.
- Use PowerShell for basic system investigation.
- Explain Active Directory, Kerberos and NTLM.
- Identify important Windows Event IDs.
- Understand the role of Sysmon.
- Correlate events to build a basic investigation timeline.
- Document findings in a structured SOC report.

---

**Month 1 Status: Theory and Assessments Completed**

The next phase is practical investigation: performing safe labs, collecting screenshots and documenting verified findings in the GitHub portfolio.
