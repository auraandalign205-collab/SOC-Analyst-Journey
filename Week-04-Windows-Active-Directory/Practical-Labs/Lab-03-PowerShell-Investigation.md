# Lab 03 – PowerShell Investigation for SOC Analysts

## 1. Objective

The objective of this lab was to use Windows PowerShell for endpoint investigation, system administration and security monitoring.

PowerShell is an important tool for SOC analysts because it provides access to processes, services, network connections, system information and Windows event logs.

## 2. Environment

- Operating System: Windows 10 Pro
- Architecture: 64-bit
- Shell: Windows PowerShell
- Privileges: Administrator for protected system information

## 3. Tools Used

- Windows PowerShell
- CIM and WMI
- Windows Event Logging
- Windows Networking Cmdlets

## 4. Practical Investigation Tasks

### Task 1 – System Information

```powershell
Get-ComputerInfo |
Select-Object WindowsProductName, WindowsVersion, OsArchitecture
```

Purpose:
- Identify the Windows edition.
- Review operating-system version.
- Determine system architecture.

### Task 2 – Process Investigation

```powershell
Get-Process |
Select-Object ProcessName, Id, CPU |
Format-Table -AutoSize
```

Purpose:
- Enumerate running processes.
- Identify process names and IDs.
- Support endpoint process investigation.

### Task 3 – Service Investigation

```powershell
Get-Service |
Select-Object Name, Status, StartType |
Format-Table -AutoSize
```

Purpose:
- Review installed services.
- Identify running and stopped services.
- Examine service startup configurations.

### Task 4 – Network Connection Investigation

```powershell
Get-NetTCPConnection |
Select-Object LocalAddress, LocalPort,
RemoteAddress, RemotePort, State |
Format-Table -AutoSize
```

Purpose:
- Inspect TCP connections.
- Identify local and remote endpoints.
- Review connection states.

### Task 5 – Windows Event Investigation

```powershell
Get-WinEvent -ListLog * |
Select-Object -First 15 LogName, IsEnabled
```

Purpose:
- Enumerate available Windows event logs.
- Identify logs available for security investigations.

### Task 6 – Command Pipeline Investigation

```powershell
Get-Process |
Sort-Object CPU -Descending |
Select-Object -First 10 ProcessName, Id, CPU
```

Purpose:
- Sort processes by CPU usage.
- Identify processes consuming comparatively more CPU resources.
- Demonstrate PowerShell pipeline operations.

## 5. Findings and Analysis

The practical exercises demonstrated how PowerShell can collect information from different Windows subsystems.

Process enumeration provided visibility into running applications, while service enumeration exposed service status and startup configurations.

Network connection commands provided information about TCP endpoints and connection states.

Windows event-log enumeration demonstrated how analysts can identify available logging sources before beginning an investigation.

PowerShell pipelines allowed command output to be filtered, sorted and formatted for easier analysis.

## 6. SOC Relevance

PowerShell investigation techniques help SOC analysts:

1. Collect endpoint information efficiently.
2. Investigate unusual processes and services.
3. Examine active network connections.
4. Identify available Windows logging sources.
5. Automate repetitive investigation tasks.
6. Collect evidence during incident response.

## 7. Screenshots

1. `10-PowerShell-System-Information.png`
2. `11-PowerShell-Process-Investigation.png`
3. `12-PowerShell-Service-Investigation.png`
4. `13-PowerShell-Network-Connections.png`

## 8. Security Considerations

PowerShell is a legitimate Windows administration tool, but attackers may also abuse it for malicious execution, reconnaissance and automation.

SOC analysts should examine suspicious PowerShell activity using command-line logging, PowerShell operational logs, process creation events and related endpoint telemetry.

## 9. Limitations

The commands in this lab provide basic endpoint visibility. They do not independently establish malicious activity.

Some protected information and event logs require elevated permissions. Available results also depend on Windows configuration and logging settings.

## 10. Conclusion

This lab demonstrated the use of PowerShell for Windows endpoint reconnaissance and investigation. These skills provide a foundation for security monitoring, evidence collection and SOC automation.
