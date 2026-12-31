# Day 01 – Windows Fundamentals and Processes

## 1. Introduction to Windows Operating System

Microsoft Windows is an operating system that manages computer hardware, software, memory, files, users, processes, and system resources.

From a Security Operations Center (SOC) perspective, understanding Windows is important because many organizations use Windows endpoints and servers. Security analysts investigate Windows activity to identify suspicious behavior, malware execution, unauthorized access, and persistence.

### Key Responsibilities of Windows

- Process and memory management
- File and directory management
- User and account management
- Hardware and device management
- Network communication
- Security and access control
- Event logging and system monitoring

## 2. Important Windows Directories

Windows stores system files, application data, temporary files, and security logs in different directories.

### C:\Windows\System32

Contains important Windows system files, executable programs, libraries, and administrative utilities.

Examples:

- `cmd.exe` – Command Prompt
- `WindowsPowerShell` – PowerShell components
- `services.exe` – Service Control Manager
- `lsass.exe` – Local Security Authority Subsystem Service

**SOC relevance:** Investigate unexpected executables in system directories and verify their paths, digital signatures, and behavior. Malware can also imitate legitimate Windows filenames.

### C:\Windows\Prefetch

Stores information used by Windows to help applications start faster.

Prefetch files may provide useful forensic clues about application execution.

**SOC relevance:** Prefetch artifacts can help investigators understand whether an application may have executed. Their presence or absence alone does not prove malicious activity.

### C:\Users\<Username>\AppData\Roaming

Stores application-specific data that can follow a user profile between systems in some managed environments.

**SOC relevance:** Investigate unexpected executables, scripts, and startup-related files in this location.

### C:\Users\<Username>\AppData\Local

Stores local application data, caches, and temporary application information.

**SOC relevance:** Unusual executable files or scripts in this directory may require investigation.

### %TEMP%

Contains temporary files created by Windows and applications.

**SOC relevance:** Attackers may use temporary directories to stage scripts, downloaded files, or malicious executables. However, legitimate applications also use this location.

### C:\ProgramData

Stores application data that may be shared across user accounts.

**SOC relevance:** Investigate unfamiliar executables, scripts, and configuration files that appear unexpectedly.

### C:\Windows\System32\winevt\Logs

Stores Windows Event Log files, usually with the `.evtx` extension.

**SOC relevance:** Security analysts examine these logs to investigate authentication, system activity, account changes, and security events.

## 3. Windows Environment Variables

Environment variables are named values that help Windows and applications locate directories and system resources.

| Variable | Purpose |
|---|---|
| `%WINDIR%` | Windows installation directory |
| `%SYSTEMROOT%` | Windows system directory |
| `%USERPROFILE%` | Current user's profile directory |
| `%APPDATA%` | Current user's Roaming AppData |
| `%LOCALAPPDATA%` | Current user's Local AppData |
| `%TEMP%` | Current user's temporary directory |
| `%PROGRAMDATA%` | Shared application data directory |

These variables are useful during investigations because paths may differ between computers and user accounts.

## 4. Windows Processes

A process is a running instance of a program.

When an application starts, Windows creates a process and assigns it a Process ID (PID).

Each process may contain:

- Process name
- Process ID (PID)
- Parent Process ID (PPID)
- Executable path
- Command-line arguments
- User account
- Start time
- Memory and resource usage

### Process ID (PID)

A PID is a numeric identifier assigned to a running process.

Example:

`explorer.exe` – PID 2450

The PID helps analysts identify and investigate a particular running process. PIDs may be reused after a process terminates.

### Parent and Child Processes

A parent process starts another process, creating a parent-child relationship.

Example:

`explorer.exe → notepad.exe`

Here, Explorer is the parent and Notepad is the child.

Process relationships are important because attackers may abuse legitimate applications to launch suspicious programs.

## 5. Important Windows Processes

| Process | Purpose |
|---|---|
| `System` | Represents important kernel-level system activity |
| `smss.exe` | Session Manager Subsystem |
| `csrss.exe` | Client Server Runtime Process |
| `wininit.exe` | Initializes important Windows processes |
| `services.exe` | Service Control Manager |
| `lsass.exe` | Local Security Authority Subsystem Service |
| `svchost.exe` | Hosts Windows services |
| `explorer.exe` | Windows shell and graphical interface |

### Important Security Observations

- `lsass.exe` handles important local security and authentication functions.
- `services.exe` manages Windows services.
- `svchost.exe` hosts services that run from DLLs.
- Multiple `svchost.exe` processes can be normal.
- A process name alone is not enough to establish legitimacy.

Always investigate executable paths, signatures, command lines, parent processes, users, and related activity.

## 6. Windows Process Investigation

SOC analysts investigate processes to determine whether they are legitimate or potentially suspicious.

### Normal Process Example

`explorer.exe → notepad.exe`

A user opens Notepad from the Windows desktop.

This is a common and expected process relationship.

### Suspicious Process Example

`WINWORD.EXE → powershell.exe`

Microsoft Word launches PowerShell.

This may indicate malicious document behavior, especially when combined with suspicious command-line arguments or unexpected network connections.

It is an investigation indicator, not automatic proof of malware.

### Common Suspicious Indicators

- Office applications launching PowerShell or Command Prompt unexpectedly.
- PowerShell using `-EncodedCommand`.
- Execution from `%TEMP%` or `%APPDATA%`.
- Executables with misleading names.
- Unexpected parent-child process relationships.
- Unusual command-line arguments.
- Processes communicating with unfamiliar external destinations.

## 7. Useful Windows Investigation Commands

### List Running Processes

```powershell
Get-Process
```

Displays currently running processes.

### Display Process IDs and Names

```powershell
Get-Process | Select-Object ProcessName, Id
```

### Inspect a Specific Process

```powershell
Get-Process -Name powershell
```

### Display Services

```powershell
Get-Service
```

### Display Process Executable Paths

```powershell
Get-CimInstance Win32_Process |
Select-Object ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine
```

This is useful for examining process paths, parent relationships, and command lines.

## 8. Windows Security Investigation

During a Windows investigation, analysts should ask:

1. Which user account started the process?
2. What is the process name?
3. What is its PID and parent PID?
4. Where is the executable located?
5. What command-line arguments were used?
6. When did the process start?
7. Did it establish network connections?
8. Did it create or modify files?
9. Did it change Registry settings?
10. Is the activity consistent with normal business behavior?

## 9. SOC Analyst Best Practices

- Verify process paths and digital signatures.
- Examine parent-child process relationships.
- Review command-line arguments.
- Correlate process activity with Windows Event Logs and Sysmon.
- Investigate suspicious files without executing them.
- Preserve relevant evidence and timestamps.
- Avoid terminating processes or deleting files before collecting necessary evidence.
- Document findings clearly.

## 10. Key Takeaways

- Windows manages processes, services, users, files, and system resources.
- Important directories contain system files, application data, temporary files, and event logs.
- Environment variables provide convenient references to Windows directories.
- Every running process has a PID, and processes may have parent-child relationships.
- Legitimate Windows process names can be imitated by malware.
- Suspicious process behavior must be investigated using multiple sources of evidence.
- Process investigation is an essential SOC Analyst skill.

## Conclusion

Windows fundamentals provide the foundation for endpoint security monitoring and incident investigation. Understanding system directories, environment variables, processes, and process relationships helps SOC analysts identify unusual activity and investigate potential threats effectively.
