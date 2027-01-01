# Lab 06 – Windows Event Log Investigation

## 1. Objective

The objective of this lab was to understand how Windows records system, authentication, and PowerShell activity through Event Logs. The investigation focused on identifying useful security events and understanding how Sysmon can provide additional endpoint visibility.

## 2. Environment

- **Operating System:** Windows 10 Pro
- **Architecture:** 64-bit
- **Tools:** Windows Event Viewer, Windows PowerShell
- **Sysmon Status:** Not installed or configured during the initial investigation.

## 3. Windows Event Log Investigation

Windows Event Logs provide a record of activities performed by the operating system, applications, and users.

The main log categories include:

- **Application:** Application-related events.
- **System:** Windows system and service events.
- **Security:** Authentication and security-related events.
- **Setup:** Windows installation and update events.
- **Forwarded Events:** Events collected from other computers.

### Opening Event Viewer

Command:

```powershell
eventvwr.msc
```

Event Viewer provides a graphical interface for browsing and filtering Windows logs.

## 4. Security Event Investigation

The Windows Security log contains valuable authentication and account activity.

Important event IDs:

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logoff |
| 4648 | Logon using explicit credentials |
| 4672 | Special privileges assigned to a new logon |

### Retrieving Authentication Events

Run PowerShell as Administrator when required to access the Security log.

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624, 4625
} -MaxEvents 20
```

This command retrieves recent successful and failed logon events.

**SOC relevance:** Analysts can investigate repeated failed logons, unusual authentication activity, unexpected account access, and suspicious privilege assignments.

## 5. PowerShell Event Log Investigation

PowerShell activity can be recorded in Windows event logs.

Command:

```powershell
Get-WinEvent -LogName 'Windows PowerShell' -MaxEvents 15
```

This retrieves recent events from the Windows PowerShell log.

Useful PowerShell logging channels include:

- Windows PowerShell
- Microsoft-Windows-PowerShell/Operational

To inspect the available event logs:

```powershell
Get-WinEvent -ListLog *PowerShell* |
Select-Object LogName, IsEnabled
```

**SOC relevance:** PowerShell logs can help analysts investigate suspicious scripts, administrative commands, and potentially malicious execution activity. The available evidence depends on the logging configuration.

## 6. Sysmon Investigation

Sysmon (System Monitor) is a Microsoft Sysinternals tool that provides detailed information about system activity.

During the initial investigation, Sysmon was not detected on the workstation.

Verification command:

```powershell
Get-WinEvent -ListLog *Sysmon* -ErrorAction SilentlyContinue |
Select-Object LogName, IsEnabled
```

No Sysmon event log was returned during this check.

### Important Sysmon Event IDs

| Event ID | Description |
|---|---|
| 1 | Process creation |
| 3 | Network connection |
| 22 | DNS query |

These are **Sysmon event IDs**, not standard Windows Security event IDs.

Sysmon must be installed and appropriately configured before these events can be collected. Event ID 3, for example, depends on the relevant network-connection monitoring configuration.

**SOC relevance:** Sysmon can help correlate process execution, network connections, and DNS activity during endpoint investigations.

## 7. Screenshots

The following screenshots document the Windows event-log investigation:

| Screenshot | Description |
|---|---|
| 21-Event-Viewer-Overview.png | Event Viewer interface and log categories |
| 22-Windows-Security-Events.png | Windows Security event investigation |
| 23-PowerShell-Operational-Logs.png | PowerShell event-log investigation |
| 24-Sysmon-Process-Creation-Events.png | Pending: Sysmon Event ID 1 |
| 25-Sysmon-Network-Events.png | Pending: Sysmon Event ID 3 |

**Note:** Screenshots 24 and 25 remain pending until Sysmon is installed and configured. They must not be represented as completed evidence.

## 8. Key Findings and Limitations

- Windows Event Viewer provides centralized access to operating-system and application logs.
- Security events 4624 and 4625 are useful for investigating successful and failed logons.
- Administrator privileges may be required to read certain Security log records.
- PowerShell logs can provide evidence of command and script activity, depending on enabled logging settings.
- Sysmon was not available during the initial investigation, so Sysmon event collection was not completed.
- Event IDs must be interpreted with their correct provider and log source.

## 9. SOC Analyst Learning Outcomes

After completing this lab, I understand how to:

1. Navigate Windows Event Viewer.
2. Identify important Windows Security event IDs.
3. Retrieve authentication events using `Get-WinEvent`.
4. Inspect PowerShell event logs.
5. Verify whether Sysmon is available.
6. Distinguish native Windows events from Sysmon events.
7. Recognize the importance of endpoint logging during incident investigations.

## 10. Conclusion

Windows Event Logs are an essential source of evidence for SOC analysts. They help investigate authentication activity, PowerShell execution, and system behavior. Sysmon can extend this visibility by providing detailed process and network telemetry, but its events can only be investigated after proper installation and configuration.
