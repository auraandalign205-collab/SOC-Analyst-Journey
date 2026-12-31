# Day 02 – Windows Registry and Persistence

## 1. Introduction to Windows Registry

The Windows Registry is a hierarchical database that stores configuration settings and information used by Windows, hardware, applications, and user accounts.

It helps Windows remember system configurations, application preferences, device settings, and user-specific information.

From a Security Operations Center (SOC) perspective, the Registry is important because attackers may modify Registry settings to maintain access to a compromised system.

### What Does the Registry Store?

- Windows system configuration
- Application settings
- User preferences
- Hardware configuration
- Installed software information
- Service configuration
- Startup application settings

## 2. Windows Registry Editor

Windows provides a graphical tool called Registry Editor to view and manage Registry settings.

**Registry Editor executable:**

`regedit.exe`

To open it:

1. Press `Win + R`.
2. Type `regedit`.
3. Press Enter.
4. Approve the User Account Control prompt if required.

**Important:** Modifying Registry values incorrectly can cause application or system problems. SOC investigations should generally begin with read-only inspection.

## 3. Registry Structure

The Windows Registry is organized into keys, subkeys, and values.

### Registry Key

A Registry key is similar to a folder. It organizes related settings.

### Registry Subkey

A subkey is a key stored inside another key.

### Registry Value

A Registry value stores the actual configuration data.

Common Registry value types include:

| Value Type | Purpose |
|---|---|
| REG_SZ | Text string |
| REG_DWORD | 32-bit number |
| REG_QWORD | 64-bit number |
| REG_BINARY | Binary data |
| REG_MULTI_SZ | Multiple strings |
| REG_EXPAND_SZ | String containing expandable environment variables |

## 4. Important Registry Root Keys

Windows provides several predefined root keys.

### HKEY_LOCAL_MACHINE (HKLM)

Stores settings that apply to the entire computer.

Examples:

- Installed software configuration
- Windows system settings
- Service configuration
- Computer-wide startup entries

**SOC relevance:** Investigate suspicious computer-wide startup entries and unexpected service configurations.

### HKEY_CURRENT_USER (HKCU)

Stores settings for the currently logged-in user.

Examples:

- User preferences
- Application settings
- User-specific startup entries

**SOC relevance:** Malware may create startup entries under the current user's Registry hive to execute when that user logs in.

### HKEY_CLASSES_ROOT (HKCR)

Contains information about file associations and application classes.

**SOC relevance:** Investigate unexpected changes to file associations or application handling.

### HKEY_USERS (HKU)

Contains loaded user profile Registry hives.

**SOC relevance:** Analysts may inspect settings belonging to different logged-in user profiles.

### HKEY_CURRENT_CONFIG (HKCC)

Contains information about the current hardware profile.

**SOC relevance:** It can provide configuration context during system investigation.

## 5. Windows Registry Persistence

Persistence is a technique attackers use to maintain access to a compromised system even after a restart, logout, or process termination.

The Windows Registry provides several locations where programs can be configured to start automatically.

### Registry Run Key

A Run key allows an application to start automatically when a user logs in.

**Current-user Run key:**

`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`

This applies to the current user.

**Local-machine Run key:**

`HKLM\Software\Microsoft\Windows\CurrentVersion\Run`

This applies more broadly to users on the computer.

### RunOnce Key

RunOnce entries are intended to execute a configured command once during the applicable startup or logon process, after which the entry is normally removed.

Common locations:

- `HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce`
- `HKLM\Software\Microsoft\Windows\CurrentVersion\RunOnce`

### Why Attackers Abuse Run Keys

An attacker may add an executable or script to a Run key so that it starts automatically during a future logon.

Example of a suspicious-looking entry:

`C:\Users\User\AppData\Roaming\update.exe`

This path deserves investigation, but its location alone does not prove that it is malicious.

## 6. Windows Service Persistence

Windows services are background programs that can run without a user opening an application.

Services may be configured to start automatically with Windows.

Attackers may abuse service configuration to establish persistence.

### Important Registry Location

`HKLM\System\CurrentControlSet\Services`

This location stores Windows service configuration information.

### Important Service Information

- Service name
- Display name
- Startup type
- Service state
- Executable path
- Service account

### ImagePath

The `ImagePath` value identifies the executable or command configured to run for a service.

**SOC relevance:** An unexpected service executable path, unfamiliar binary, or unusual service account may require investigation.

## 7. Registry Investigation with PowerShell

PowerShell provides commands for examining Registry entries.

### Inspect Current-User Run Entries

```powershell
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"
```

### Inspect Computer-Wide Run Entries

```powershell
Get-ItemProperty "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run"
```

### Inspect Current-User RunOnce Entries

```powershell
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\RunOnce"
```

### Inspect Windows Services

```powershell
Get-CimInstance Win32_Service |
Select-Object Name, State, StartMode, PathName
```

The `PathName` field helps identify the executable configured for a service.

## 8. Suspicious Registry Indicators

SOC analysts should investigate Registry entries with characteristics such as:

- Unknown executable names.
- Executables stored in unexpected temporary directories.
- Startup entries pointing to `%TEMP%` or `%APPDATA%`.
- Unusual PowerShell or script commands.
- Recently created entries without an expected software installation.
- Services with suspicious executable paths.
- Unexpected changes to important system settings.
- Entries associated with unusual user accounts.

**Important:** These are investigation indicators, not automatic proof of malware. Legitimate software can also create Registry startup entries and services.

## 9. Registry Investigation Workflow

When investigating a suspicious Registry entry:

1. Identify the Registry key and value name.
2. Record the complete executable path or command.
3. Determine which user or computer the entry affects.
4. Check file creation and modification timestamps where available.
5. Inspect the executable's digital signature and hash.
6. Examine related process execution activity.
7. Correlate findings with Windows Event Logs and Sysmon.
8. Check for related network connections.
9. Document the evidence and assessment.
10. Follow the organization's incident response procedure.

## 10. Sysmon and Registry Monitoring

Sysmon can provide detailed information about Registry activity when the relevant events are enabled in its configuration.

Important Sysmon Event IDs:

| Event ID | Description |
|---|---|
| 12 | Registry object create/delete |
| 13 | Registry value set |
| 14 | Registry key/value rename |

These events can help analysts investigate Registry changes associated with suspicious activity.

**Important:** Sysmon event availability depends on the installed configuration. The absence of an event does not prove that no Registry activity occurred.

## 11. Safe Investigation Practices

- Begin with read-only Registry inspection.
- Record the original key, value, and data.
- Do not delete unfamiliar entries immediately.
- Do not modify Registry settings without authorization.
- Export or back up relevant Registry keys before approved changes.
- Preserve timestamps and supporting evidence.
- Correlate Registry activity with process and log information.

## 12. Key Takeaways

- The Windows Registry stores system, application, and user configuration.
- Registry keys organize settings, while Registry values store configuration data.
- HKLM contains computer-wide settings.
- HKCU contains settings for the current user.
- Run and RunOnce keys can configure automatic application execution.
- Windows services can also be abused for persistence.
- The ImagePath value identifies the executable configured for a service.
- Sysmon Events 12, 13, and 14 help monitor Registry activity.
- Suspicious Registry entries must be investigated using supporting evidence.

## Conclusion

Understanding the Windows Registry is essential for SOC analysts because Registry modifications can be used to establish persistence and change system behavior. By inspecting startup entries, service configurations, and Registry events, analysts can identify suspicious changes and investigate potential endpoint compromise.
