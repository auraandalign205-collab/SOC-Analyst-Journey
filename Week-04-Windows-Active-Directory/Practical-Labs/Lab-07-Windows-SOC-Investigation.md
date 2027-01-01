# Lab 07 – Windows SOC Investigation and Incident Analysis

## 1. Objective

The objective of this lab was to understand how a SOC analyst investigates suspicious Windows activity by combining system information, running processes, network connections, authentication events, and Windows Event Logs.

The focus was on building an investigation workflow rather than relying on a single command or event.

## 2. Environment

- **Operating System:** Windows 10 Pro
- **Architecture:** 64-bit
- **Shell:** Windows PowerShell
- **Investigation Tools:** PowerShell, Event Viewer, Windows networking commands
- **Environment Limitation:** Standalone WORKGROUP workstation without a configured Active Directory domain controller.
- **Sysmon:** Not installed or configured during the initial investigation.

## 3. Step 1 – Identify the System and User

Commands:

```powershell
hostname
whoami
Get-ComputerInfo |
Select-Object WindowsProductName, WindowsVersion, OsArchitecture
```

Purpose:

- Identify the computer.
- Identify the currently logged-in user.
- Confirm the operating system and architecture.

**SOC relevance:** Establishing the host and user identity helps an analyst understand which endpoint is being investigated and who is associated with its activity.

## 4. Step 2 – Investigate Running Processes

Command:

```powershell
Get-Process |
Sort-Object CPU -Descending |
Select-Object -First 15 ProcessName, Id, CPU
```

To inspect process details:

```powershell
Get-CimInstance Win32_Process |
Select-Object ProcessId, ParentProcessId, Name, ExecutablePath
```

Investigation points:

- Identify unfamiliar process names.
- Review process IDs.
- Examine parent-child process relationships.
- Check executable paths when available.
- Look for unexpected process behavior.

**SOC relevance:** Process investigation helps identify potentially suspicious execution and unusual parent-child relationships.

A process must not be classified as malicious based only on its name. Its path, behavior, parent process, command line, signature, and surrounding evidence should also be examined.

## 5. Step 3 – Investigate Network Connections

Command:

```powershell
Get-NetTCPConnection |
Select-Object LocalAddress, LocalPort, RemoteAddress,
RemotePort, State, OwningProcess
```

To identify the process associated with a connection:

```powershell
Get-Process -Id <PID>
```

Replace `<PID>` with the actual process ID from the network connection output.

Investigation points:

- Identify listening ports.
- Review established connections.
- Examine unfamiliar remote addresses.
- Correlate connection ownership with running processes.
- Investigate unexpected network activity.

**SOC relevance:** Network connection analysis helps identify potentially suspicious communication and connect network activity to a local process.

## 6. Step 4 – Review Authentication Events

Important Windows Security event IDs:

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logoff |
| 4648 | Explicit credentials used |
| 4672 | Special privileges assigned |

Command:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624, 4625, 4648, 4672
} -MaxEvents 30
```

Run PowerShell as Administrator if access to the Security log requires elevated privileges.

Investigation points:

- Identify unusual failed logons.
- Review successful logons following repeated failures.
- Examine account names and logon types.
- Investigate unexpected privileged logons.

**SOC relevance:** Authentication events can help identify suspicious account access, password-guessing attempts, and unexpected privilege use.

## 7. Step 5 – Review PowerShell Activity

Command:

```powershell
Get-WinEvent -LogName 'Windows PowerShell' -MaxEvents 20
```

Check available PowerShell logs:

```powershell
Get-WinEvent -ListLog *PowerShell* |
Select-Object LogName, IsEnabled
```

Investigation points:

- Review available PowerShell activity.
- Identify unusual administrative activity.
- Look for suspicious script execution evidence.
- Check whether relevant logging channels are enabled.

**SOC relevance:** PowerShell is a legitimate administration tool but can also be abused. Its logs can provide valuable investigation evidence when appropriate logging is enabled.

## 8. Step 6 – Correlate Evidence

A SOC analyst should combine multiple sources instead of investigating events independently.

Example investigation workflow:

| Evidence Source | Investigation Question |
|---|---|
| System information | Which endpoint is involved? |
| User information | Which account is active? |
| Process list | What is running? |
| Process relationships | Which process launched another process? |
| Network connections | Which remote systems are being contacted? |
| Security logs | Are there unusual authentication events? |
| PowerShell logs | Is there evidence of suspicious command activity? |
| Sysmon logs | Is additional process or network telemetry available? |

**Important:** Correlation means comparing timestamps, usernames, process IDs, and other available fields. It does not automatically prove that an incident occurred.

## 9. Step 7 – Build an Investigation Timeline

A timeline helps organize events in chronological order.

Example structure:

| Time | Evidence Source | Observation | Investigation Status |
|---|---|---|---|
| [Timestamp] | Security Log | [Event observation] | [Reviewed / Pending] |
| [Timestamp] | Process List | [Process observation] | [Reviewed / Pending] |
| [Timestamp] | Network Connections | [Connection observation] | [Reviewed / Pending] |
| [Timestamp] | PowerShell Log | [Log observation] | [Reviewed / Pending] |

Use actual timestamps and observations from collected evidence. Do not invent events or timestamps.

## 10. Step 8 – Evidence Collection

For a basic investigation, useful evidence includes:

- Hostname and operating-system information.
- Current username.
- Process names and process IDs.
- Parent process IDs.
- Executable paths, when available.
- Network connection details.
- Relevant Windows Security events.
- Relevant PowerShell events.
- Screenshots and investigation notes.

Evidence should be recorded with its source and collection time.

Avoid changing, deleting, or modifying suspicious files during evidence collection. In a real incident, follow the organization's evidence-handling and incident-response procedures.

## 11. Screenshots

The following screenshots document the final SOC investigation workflow:

| Screenshot | Description |
|---|---|
| 26-Windows-SOC-Investigation-Timeline.png | Investigation timeline and evidence correlation |
| 27-Process-Parent-Child-Investigation.png | Process and parent-process investigation |
| 28-Windows-Network-Connection-Correlation.png | Network connection and process correlation |
| 29-Windows-SOC-Investigation-Report.png | Final investigation report |

Only capture screenshots of procedures and results actually completed. If a screenshot requires Sysmon or Active Directory evidence that is not available, label it as pending rather than presenting simulated output as real evidence.

## 12. Environment Limitations

The investigation was performed on a standalone Windows 10 Pro workstation.

The following limitations applied:

- No Active Directory domain controller was configured.
- Domain-based Kerberos activity could not be fully demonstrated.
- Sysmon was not installed or configured during the initial investigation.
- Some event records depend on Windows logging settings and available system activity.
- A single workstation cannot demonstrate every enterprise SOC investigation scenario.

These limitations do not prevent learning the investigation workflow, but they must be considered when interpreting the evidence.

## 13. SOC Analyst Learning Outcomes

After completing this lab, I understand how to:

1. Identify a Windows endpoint and its active user.
2. Investigate running processes and parent-child relationships.
3. Review active network connections.
4. Investigate successful and failed authentication events.
5. Review PowerShell event logs.
6. Correlate evidence from multiple Windows sources.
7. Organize observations into a chronological timeline.
8. Document investigation findings and limitations.
9. Avoid declaring activity malicious without sufficient evidence.

## 14. Conclusion

A Windows SOC investigation requires more than checking one event or process. Analysts must combine endpoint information, process activity, network connections, and event logs to understand what happened.

This lab established a basic Windows endpoint investigation workflow and highlighted the importance of evidence correlation, accurate documentation, and acknowledging environment limitations.
