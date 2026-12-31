# Day 03 – PowerShell for SOC Analysts

## 1. Introduction to PowerShell

PowerShell is a command-line shell and scripting language developed by Microsoft.

It allows administrators and security analysts to manage Windows systems, automate tasks, investigate processes, collect system information, and analyze security events.

From a Security Operations Center (SOC) perspective, PowerShell is important because analysts use it for system investigation and attackers may also abuse it to execute malicious commands.

### Common Uses of PowerShell

- Process investigation
- Service monitoring
- Network connection investigation
- User account inspection
- Scheduled task investigation
- Windows Event Log analysis
- System administration
- Security automation

## 2. Opening PowerShell

PowerShell can be opened in several ways:

1. Search for PowerShell in the Windows Start menu.
2. Press `Win + R`, type `powershell`, and press Enter.
3. Open Windows Terminal and select PowerShell.

Some administrative commands require an elevated PowerShell session.

**Important:** Run commands with administrator privileges only when necessary and authorized.

## 3. Understanding PowerShell Commands

PowerShell commands are commonly called cmdlets.

Most cmdlets follow a standard naming format:

`Verb-Noun`

Examples:

| Cmdlet | Purpose |
|---|---|
| Get-Process | Displays running processes |
| Get-Service | Displays Windows services |
| Get-LocalUser | Displays local user accounts |
| Get-ScheduledTask | Displays scheduled tasks |
| Get-ChildItem | Lists files and directories |
| Get-WinEvent | Retrieves Windows Event Logs |
| Get-Command | Lists available commands |
| Get-Help | Displays command help |

PowerShell is object-based. Unlike traditional command-line tools that mainly produce text, PowerShell cmdlets return structured objects that can be filtered and processed.

## 4. Process Investigation

SOC analysts investigate processes to identify suspicious program execution.

### Display Running Processes

```powershell
Get-
