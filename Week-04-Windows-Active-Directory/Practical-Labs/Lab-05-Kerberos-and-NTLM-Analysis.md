# Lab 05 – Kerberos and NTLM Authentication Analysis

## 1. Objective

The objective of this lab was to understand Windows authentication mechanisms, particularly Kerberos and NTLM, and investigate authentication-related activity using PowerShell and Windows Security event logs.

These protocols are important in enterprise environments because they support identity verification and access to network resources.

## 2. Environment

- Operating System: Windows 10 Pro
- Architecture: 64-bit
- Shell: Windows PowerShell
- Computer Membership: WORKGROUP
- Domain Controller: Not configured

## 3. Tools Used

- Windows PowerShell
- Windows Security Event Log
- Klist utility
- Get-WinEvent

## 4. Practical Investigation Tasks

### Task 1 – Kerberos Ticket Investigation

```powershell
klist
```

Purpose:
- Examine cached Kerberos tickets.
- Identify available Ticket-Granting Tickets (TGTs).
- Review service tickets and ticket expiration information when present.

### Task 2 – Successful and Failed Logon Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624,4625
} -MaxEvents 15 |
Select-Object TimeCreated, Id, ProviderName |
Format-Table -AutoSize
```

Purpose:
- Event ID 4624: Successful logon.
- Event ID 4625: Failed logon.
- Review authentication-related timestamps.

### Task 3 – NTLM Credential Validation Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4776
} -MaxEvents 10 |
Select-Object TimeCreated, Id, ProviderName |
Format-Table -AutoSize
```

Purpose:
- Investigate NTLM credential validation activity.
- Review event timestamps.
- Identify matching authentication records when available.

## 5. Authentication Concepts Studied

### Kerberos

Kerberos is a ticket-based authentication protocol commonly used in Active Directory domain environments.

Important components:

- KDC: Key Distribution Center.
- TGT: Ticket-Granting Ticket.
- TGS: Ticket-Granting Service.
- Service Ticket: Used to access a particular service.

### NTLM

NTLM is a Microsoft authentication protocol that uses a challenge-response mechanism.

It may be encountered in legacy systems and environments where Kerberos authentication is unavailable or not negotiated.

### Important Security Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4768 | Kerberos TGT requested |
| 4769 | Kerberos service ticket requested |
| 4771 | Kerberos pre-authentication failed |
| 4776 | NTLM credential validation |

Note: Domain-controller-specific Kerberos events such as 4768 and 4769 are generally investigated on Domain Controllers.

## 6. Findings and Analysis

The Kerberos ticket inspection command was used to examine the current logon session's ticket cache.

The workstation was configured as a WORKGROUP computer rather than a domain-joined system. Therefore, domain Kerberos tickets and domain authentication activity were not guaranteed to be available.

The Security event-log investigation initially encountered an authorization error because the PowerShell session was not elevated. Running PowerShell as Administrator resolved the access issue.

The successful and failed logon investigation commands could then be executed.

NTLM event investigation was attempted using Event ID 4776. The availability of matching records depends on the system's authentication activity and auditing configuration.

No unsupported conclusions about domain authentication were drawn from the standalone workstation.

## 7. SOC Relevance

Authentication investigation helps SOC analysts:

1. Identify successful and failed logon activity.
2. Investigate repeated authentication failures.
3. Understand Kerberos ticket activity.
4. Identify potential NTLM abuse.
5. Correlate authentication events with endpoint activity.
6. Investigate suspicious account access patterns.

## 8. Screenshots

1. `18-Windows-Authentication-Events.png`
2. `19-Kerberos-Authentication-Investigation.png`
3. `20-NTLM-Authentication-Investigation.png`

## 9. Limitations

The workstation was not connected to an Active Directory domain.

Consequently, domain-specific Kerberos and NTLM activity could not be fully reproduced or verified.

Authentication events depend on Windows auditing settings and actual system activity. Missing event records do not independently prove that authentication activity never occurred.

## 10. Conclusion

This lab demonstrated Windows authentication investigation techniques and the use of Security event IDs for SOC analysis.

It also highlighted the importance of understanding the difference between standalone workstation authentication and enterprise domain authentication.
