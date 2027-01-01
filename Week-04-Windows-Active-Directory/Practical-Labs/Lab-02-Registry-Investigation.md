# Lab 02 – Windows Registry Investigation

## 1. Objective

The objective of this lab was to understand the Windows Registry, investigate important Registry locations and identify common startup persistence mechanisms.

The Windows Registry stores configuration information for the operating system, users and installed applications.

## 2. Environment

- Operating System: Windows 10 Pro
- Architecture: 64-bit
- Tool: Windows Registry Editor
- Shell: Windows PowerShell

## 3. Tools Used

- Registry Editor (`regedit`)
- Windows PowerShell
- Registry Provider

## 4. Investigation Tasks

### Task 1 – Open Registry Editor

```powershell
regedit
```

Purpose:
- Open the Windows Registry Editor.
- Explore the main Registry hives.
- Understand Registry keys and values.

### Task 2 – Investigate Current User Run Key

```powershell
Get-ItemProperty `
"HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"
```

Purpose:
- Examine startup entries configured for the current user.
- Identify applications configured to launch at user logon.

### Task 3 – Investigate Local Machine Run Key

```powershell
Get-ItemProperty `
"HKLM:\Software\Microsoft\Windows\CurrentVersion\Run"
```

Purpose:
- Examine machine-wide startup entries.
- Identify programs configured to launch for users of the computer.

### Task 4 – Investigate Windows Services Registry

```powershell
Get-ChildItem `
"HKLM:\SYSTEM\CurrentControlSet\Services" |
Select-Object -First 20 Name
```

Purpose:
- Explore service-related Registry keys.
- Understand where Windows maintains service configuration information.

## 5. Important Registry Locations

| Registry Location | Purpose |
|---|---|
| HKCU | Current user configuration |
| HKLM | Local machine configuration |
| HKCU\...\CurrentVersion\Run | User startup entries |
| HKLM\...\CurrentVersion\Run | Machine-wide startup entries |
| HKLM\SYSTEM\CurrentControlSet\Services | Windows service configuration |

## 6. Findings and Analysis

The investigation focused on Registry locations commonly examined during endpoint security investigations.

Run keys are important because applications configured there may execute automatically during user logon or system startup.

The Services Registry location provides information about Windows service configuration.

Registry entries should not automatically be classified as malicious. Analysts must examine executable paths, digital signatures, file hashes, ownership and related event activity.

## 7. SOC Relevance

A SOC analyst can use Registry investigation to:

1. Identify suspicious startup entries.
2. Investigate potential persistence mechanisms.
3. Review unexpected application execution paths.
4. Examine suspicious service configurations.
5. Correlate Registry evidence with process and event-log activity.

## 8. Screenshots

1. `06-Windows-Registry-Editor.png`
2. `07-Current-User-Run-Key.png`
3. `08-Local-Machine-Run-Key.png`
4. `09-Windows-Service-Registry-Investigation.png`

## 9. Safety and Limitations

This lab involved inspection only. No Registry keys or values were modified or deleted.

The presence of a startup entry does not prove malicious persistence. Additional evidence is required before drawing conclusions.

## 10. Conclusion

This lab demonstrated how Windows Registry locations can be examined to understand startup behavior, application configuration and service persistence. Registry analysis is an important skill for Windows SOC investigations.
