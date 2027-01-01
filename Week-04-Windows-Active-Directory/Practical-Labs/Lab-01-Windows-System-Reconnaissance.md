# Lab 01 – Windows System Reconnaissance

## 1. Objective

The objective of this practical lab was to investigate a Windows endpoint and understand its system information, logged-in user, running processes, process relationships and Windows services.

System reconnaissance is an important SOC activity because analysts need to understand normal endpoint behavior before identifying suspicious activity.

## 2. Environment

- Operating System: Windows 10 Pro
- Architecture: 64-bit
- Shell: Windows PowerShell
- Investigation Type: Local Windows Endpoint Investigation

## 3. Tools Used

- Windows PowerShell
- Windows Management Instrumentation (WMI)
- CIM (Common Information Model)
- Windows Service Management

## 4. Investigation Commands

### Task 1 – System Information

```powershell
$env:COMPUTERNAME

Get-ComputerInfo |
Select-Object WindowsProductName, WindowsVersion, OsArchitecture
```

Purpose:
- Identify the endpoint hostname.
- Determine the Windows edition.
- Check the operating-system version and architecture.

### Task 2 – Current User and Hostname

```powershell
whoami
hostname
```

Purpose:
- Identify the currently logged-in account.
- Identify the endpoint hostname.

### Task 3 – Running Processes

```powershell
Get-Process |
Select-Object ProcessName, Id, CPU
```

Purpose:
- Enumerate running processes.
- Review process names and identifiers.
- Identify processes for further investigation.

### Task 4 – Parent and Child Process Investigation

```powershell
Get-CimInstance Win32_Process |
Select-Object Name, ProcessId, ParentProcessId, ExecutablePath |
Format-Table -AutoSize
```

Purpose:
- Identify process IDs.
- Examine parent process IDs.
- Review executable paths.
- Support process relationship investigation.

### Task 5 – Windows Services Investigation

```powershell
Get-Service |
Select-Object Name, DisplayName, Status, StartType |
Format-Table -AutoSize
```

Purpose:
- Enumerate Windows services.
- Review service status.
- Identify services configured for automatic or manual startup.

## 5. Findings and Analysis

The investigation commands provided visibility into important Windows endpoint components.

The system-information commands identified the operating-system edition and architecture. User and hostname commands provided endpoint identity information.

Process enumeration demonstrated how PowerShell can be used to inspect running applications and processes. ParentProcessId and ExecutablePath provide useful context when investigating unusual process execution.

Service enumeration provided visibility into Windows services and their current operational states.

## 6. SOC Relevance

A SOC analyst can use these techniques to:

1. Establish endpoint identity during an investigation.
2. Identify unusual or unexpected processes.
3. Examine parent-child process relationships.
4. Investigate suspicious executable locations.
5. Identify unexpected or unfamiliar services.
6. Collect initial endpoint evidence for incident response.

## 7. Screenshots

The following evidence files are associated with this lab:

1. `01-Windows-System-Information.png`
2. `02-Current-User-and-Hostname.png`
3. `03-Running-Processes.png`
4. `04-Process-Parent-Child-Investigation.png`
5. `05-Windows-Services-Investigation.png`

## 8. Limitations

This lab focused on local endpoint reconnaissance. Process and service enumeration alone cannot establish whether an executable or service is malicious.

Further investigation would require reviewing executable signatures, file hashes, command-line arguments, event logs and network activity.

## 9. Conclusion

This lab demonstrated fundamental Windows endpoint reconnaissance using PowerShell. These commands provide a foundation for process investigation, service analysis and endpoint evidence collection in a SOC environment.
