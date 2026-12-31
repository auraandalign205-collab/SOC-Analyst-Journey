# Day 06 – Windows Event Logs and Sysmon

## 1. Introduction to Windows Event Logs

Windows Event Logs are records of activities and events that occur within a Windows operating system.

Windows records information about user logons, failed authentication attempts, system changes, application errors, services, and security-related activities.

From a Security Operations Center (SOC) perspective, Event Logs are essential for investigating suspicious logins, unauthorized account changes, malware execution, persistence, and potential security incidents.

### Why Event Logs Matter

- Record system activity.
- Help investigate authentication attempts.
- Identify account creation and modification.
- Monitor system and service changes.
- Support incident investigation.
- Provide evidence for security monitoring.
- Help reconstruct incident timelines.

## 2. Windows Event Viewer

Event Viewer is a built-in Windows tool used to view and investigate event records.

**Executable:**

`eventvwr.msc`

### How to Open Event Viewer

1. Press `Win + R`.
2. Type `eventvwr.msc`.
3. Press Enter.
4. Expand Windows Logs.
5. Select the required log category.

### Main Windows Event Log Categories

| Log | Purpose |
|---|---|
| Security | Logons, account activity, security events |
| System | Services, drivers, startup, system events |
| Application | Application errors and activities |
| Setup | Windows installation and setup events |
| Forwarded Events | Events collected from other computers |

## 3. Windows Event Log File Location

Windows stores Event Log files in:

`C:\Windows\System32\winevt\Logs`

Most standard Windows Event Log files use the `.evtx` extension.

Examples:

- `Security.evtx`
- `System.evtx`
- `Application.evtx`

**SOC relevance:** Event records provide important evidence during investigations. Analysts should preserve relevant logs and consider log retention, collection, and access permissions.

## 4. Understanding Event Log Fields

Every Windows event contains information that helps analysts understand what happened.

Important fields include:

| Field | Meaning |
|---|---|
| Event ID | Identifies the event type |
| Level | Severity or event level |
| Source | Component that generated the event |
| Date and Time | When the event occurred |
| User | Account associated with the event, when available |
| Computer | System where the event was recorded |
| Description | Details about the event |

Analysts should examine the full event details rather than relying only on the Event ID.

## 5. Important Windows Security Event IDs

The following Security Event IDs are useful during SOC investigations.

### Authentication Events

| Event ID | Meaning |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Logoff |
| 4647 | User initiated logoff |
| 4672 | Special privileges assigned to a new logon |

### Account Management Events

| Event ID | Meaning |
|---|---|
| 4720 | User account created |
| 4722 | User account enabled |
| 4723 | Attempt to change an account password |
| 4724 | Attempt to reset an account password |
| 4725 | User account disabled |
| 4726 | User account deleted |

### Group Membership Events

| Event ID | Meaning |
|---|---|
| 4728 | Member added to a security-enabled global group |
| 4729 | Member removed from a security-enabled global group |
| 4732 | Member added to a security-enabled local group |
| 4733 | Member removed from a security-enabled local group |

### Security Policy and Audit Events

| Event ID | Meaning |
|---|---|
| 4719 | System audit policy changed |
| 1102 | Security audit log cleared |
| 4907 | Auditing settings on an object changed |

### Kerberos and NTLM Events

| Event ID | Meaning |
|---|---|
| 4768 | Kerberos TGT requested |
| 4769 | Kerberos service ticket requested |
| 4770 | Kerberos service ticket renewed |
| 4771 | Kerberos pre-authentication failed |
| 4776 | NTLM credential validation |

**SOC relevance:** These events help analysts investigate authentication failures, suspicious account changes, privilege modifications, and possible attempts to hide activity.

An event by itself does not automatically prove an attack. Always investigate the account, computer, timestamp, event details, and surrounding activity.

## 6. Windows Logon Types

Logon Type identifies the general way an account logged in.

| Logon Type | Meaning |
|---|---|
| 2 | Interactive logon |
| 3 | Network logon |
| 4 | Batch logon |
| 5 | Service logon |
| 7 | Unlock workstation |
| 8 | NetworkCleartext |
| 9 | NewCredentials |
| 10 | RemoteInteractive logon, commonly RDP |
| 11 | CachedInteractive logon |

### Important Examples

**Logon Type 2 – Interactive**

A user logs in locally at the computer.

**Logon Type 3 – Network**

A user or account accesses a network resource, such as a shared folder.

**Logon Type 5 – Service**

A service account logs in to start or run a Windows service.

**Logon Type 10 – RemoteInteractive**

A user logs in remotely through Remote Desktop Services.

### SOC Relevance

Analysts should investigate:

- Unexpected remote logons.
- Privileged accounts using unusual logon types.
- Repeated failed authentication attempts.
- Logons from unfamiliar source computers.
- Successful logons following suspicious failures.

A particular logon type is not automatically malicious. Context is essential.

## 7. Introduction to Sysmon

Sysmon stands for System Monitor.

It is a Windows system monitoring tool from Microsoft Sysinternals.

Sysmon provides detailed information about system activity, including process creation, network connections, file creation, and Registry changes.

It writes events to the Windows Event Log.

### Sysmon Event Channel

`Microsoft-Windows-Sysmon/Operational`

Analysts can access this channel through Event Viewer:

1. Open Event Viewer.
2. Expand Applications and Services Logs.
3. Expand Microsoft.
4. Open Windows.
5. Select Sysmon.
6. Select Operational.

### Why SOC Analysts Use Sysmon

- Monitor process creation.
- Investigate parent-child process relationships.
- Identify network connections.
- Monitor DNS queries.
- Investigate file creation.
- Monitor Registry activity.
- Correlate endpoint activity during incidents.

**Important:** Sysmon provides telemetry; it is not an automatic malware detector.

## 8. Important Sysmon Event IDs

| Event ID | Description |
|---|---|
| 1 | Process Create |
| 2 | File creation time changed |
| 3 | Network Connection |
| 5 | Process Terminated |
| 6 | Driver Loaded |
| 7 | Image Loaded |
| 8 | CreateRemoteThread |
| 10 | Process Access |
| 11 | File Create |
| 12 | Registry object create/delete |
| 13 | Registry value set |
| 14 | Registry key/value rename |
| 22 | DNS Query |

### Important Configuration Note

Some Sysmon event types, including Event IDs 3 and 7, are not enabled by default in the standard configuration.

Their availability depends on the Sysmon configuration being used.

The absence of an event does not prove that the activity did not occur.

## 9. Installing and Verifying Sysmon

Sysmon can be installed using supported Windows installation methods.

On supported Windows versions, an optional Windows feature may be available. Alternatively, Sysmon can be installed using the official Microsoft Sysinternals distribution.

Example installation using the official standalone executable:

```powershell
Sysmon64.exe -accepteula -i
```

### Verify Sysmon Service

```powershell
Get-Service sysmon*
```

### Open Sysmon Event Logs

```powershell
eventvwr.msc
```

Navigate to:

`Applications and Services Logs > Microsoft > Windows > Sysmon > Operational`

### Important Note

Sysmon installation and configuration may require administrator privileges. Use only approved installation sources and configurations.

## 10. Sysmon Process Creation – Event ID 1

Sysmon Event ID 1 records process creation.

It is one of the most important events for endpoint investigations.

### Important Event Fields

| Field | Purpose |
|---|---|
| Image | Executable path |
| CommandLine | Command-line arguments |
| ParentImage | Parent executable path |
| ProcessId | Process ID |
| ParentProcessId | Parent process ID |
| User | Account associated with the process |
| Hashes | Available file hash information |
| ProcessGuid | Unique identifier for the process instance |
| ParentProcessGuid | Identifier for the parent process instance |

### Example of Suspicious Activity

`WINWORD.EXE → powershell.exe`

A Microsoft Word process starts PowerShell unexpectedly.

An analyst should examine:

- Parent process.
- Full command line.
- Executable path.
- User account.
- File hashes.
- Related DNS and network events.

### Process GUID vs PID

A PID identifies a currently running process but may be reused after termination.

A Process GUID provides a unique identifier for a particular process instance in Sysmon telemetry.

Process GUIDs help analysts correlate related events more reliably.

## 11. Sysmon Network and DNS Investigation

### Event ID 3 – Network Connection

Records network connection activity when enabled in the Sysmon configuration.

Important fields may include:

- Image
- ProcessId
- ProcessGuid
- SourceIp
- SourcePort
- DestinationIp
- DestinationPort
- Protocol

**SOC relevance:** Investigate unexpected external connections, unusual destination ports, and network activity from suspicious processes.

### Event ID 22 – DNS Query

Records DNS query activity.

It helps analysts understand which domain names a process attempted to resolve.

**SOC relevance:** Investigate suspicious domains, unusual DNS activity, and DNS requests made by unexpected processes.

## 12. Sysmon File and Registry Investigation

### Event ID 11 – File Create

Records file creation activity.

**SOC relevance:** Investigate unexpected executables, scripts, and files created in temporary or user-profile directories.

### Event ID 12 – Registry Object Create/Delete

Records Registry object creation and deletion activity.

### Event ID 13 – Registry Value Set

Records Registry value modifications.

### Event ID 14 – Registry Key/Value Rename

Records Registry key or value renaming.

**SOC relevance:** These events can help investigate suspicious startup entries and other Registry-based persistence attempts.

## 13. Investigating Sysmon Events with PowerShell

PowerShell provides the `Get-WinEvent` cmdlet to retrieve Sysmon events.

### Retrieve Process Creation Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Microsoft-Windows-Sysmon/Operational"
    Id = 1
} -MaxEvents 20
```

### Retrieve Network Connection Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Microsoft-Windows-Sysmon/Operational"
    Id = 3
} -MaxEvents 20
```

### Retrieve DNS Query Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Microsoft-Windows-Sysmon/Operational"
    Id = 22
} -MaxEvents 20
```

### Retrieve File Creation Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Microsoft-Windows-Sysmon/Operational"
    Id = 11
} -MaxEvents 20
```

### Retrieve Registry Value Modification Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Microsoft-Windows-Sysmon/Operational"
    Id = 13
} -MaxEvents 20
```

## 14. Correlating Windows Event Logs and Sysmon

SOC analysts should combine multiple event sources to understand suspicious activity.

### Important Security Events

- 4624 – Successful logon
- 4625 – Failed logon
- 4688 – Process creation, when the relevant audit policy is enabled
- 4720 – User account created
- 4732 – Member added to a security-enabled local group
- 1102 – Security audit log cleared

### Important Sysmon Events

- 1 – Process Create
- 3 – Network Connection
- 11 – File Create
- 13 – Registry value set
- 22 – DNS Query

### Example Investigation

An analyst observes:

1. Security Event ID 4624 – Successful logon.
2. Sysmon Event ID 1 – Word launches PowerShell.
3. Sysmon Event ID 22 – PowerShell performs a DNS query.
4. Sysmon Event ID 3 – A network connection is established.
5. Sysmon Event ID 11 – A new file is created.
6. Sysmon Event ID 13 – A Registry value is modified.

The analyst should correlate the timestamps, accounts, process identifiers, and related activity to determine whether these events are connected.

This sequence is an investigation example, not proof of an attack.

## 15. Building an Incident Timeline

An incident timeline is a chronological record of events related to a security investigation.

It helps analysts reconstruct what happened and understand how activity developed.

### Example Timeline

| Time | Event | Description |
|---|---|---|
| 09:00 | Security 4624 | Successful user logon |
| 09:05 | Sysmon 1 | Word launches PowerShell |
| 09:06 | Sysmon 22 | DNS query recorded |
| 09:07 | Sysmon 3 | Network connection recorded |
| 09:08 | Sysmon 11 | File created |
| 09:10 | Sysmon 13 | Registry value modified |

### Important Timeline Questions

- Which account was involved?
- Which computer was affected?
- When did the activity begin?
- Which process initiated the activity?
- What network destinations were contacted?
- Were any files created?
- Were Registry settings changed?
- What was the potential impact?

### Timestamp Considerations

Analysts should:

- Normalize timestamps to a consistent time zone.
- Check whether event timestamps are in UTC or local time.
- Consider possible clock differences between systems.
- Preserve original timestamps when documenting evidence.

## 16. Windows SOC Investigation Workflow

A basic Windows event investigation can follow these steps:

1. Identify the alert or suspicious activity.
2. Collect relevant Security and Sysmon logs.
3. Identify the user and affected computer.
4. Investigate related processes and command lines.
5. Review DNS and network activity.
6. Check file creation and Registry changes.
7. Correlate events into a chronological timeline.
8. Assess the available evidence and potential impact.
9. Preserve relevant evidence.
10. Document and escalate according to organizational procedures.

## 17. SOC Analyst Best Practices

- Monitor important Security Event IDs.
- Use Sysmon to obtain additional endpoint telemetry.
- Configure logging according to organizational requirements.
- Review log retention and collection settings.
- Correlate events rather than relying on a single Event ID.
- Preserve relevant logs and timestamps.
- Protect log files against unauthorized modification or deletion.
- Investigate unusual activity in its full context.
- Document findings clearly.

## 18. Key Takeaways

- Windows Event Logs record system and security activity.
- Event Viewer is used to inspect Windows logs.
- Windows Event Logs commonly use the `.evtx` format.
- Security Event ID 4624 records successful logons.
- Security Event ID 4625 records failed logons.
- Security Event ID 1102 records Security audit log clearing.
- Event ID 4768 relates to Kerberos TGT requests.
- Sysmon provides detailed endpoint telemetry.
- Sysmon Event ID 1 records process creation.
- Sysmon Event ID 3 records network connections.
- Sysmon Event ID 22 records DNS queries.
- Sysmon Event ID 11 records file creation.
- Sysmon Event ID 13 records Registry value modifications.
- Correlating multiple events helps reconstruct suspicious activity.
- Incident timelines support accurate investigation and documentation.

## Conclusion

Windows Event Logs and Sysmon are essential sources of endpoint security evidence. By understanding important Event IDs, logon types, process events, network activity, and Registry changes, SOC analysts can investigate suspicious behavior, correlate evidence, and reconstruct potential security incidents.
