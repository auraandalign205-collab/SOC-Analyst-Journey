# Week 04 – Windows, Active Directory & Security Monitoring

## Overview

Week 04 focuses on Windows operating system fundamentals, Windows Registry, PowerShell, Active Directory, authentication protocols, Windows Event Logs, and endpoint investigation techniques.

The objective was to develop foundational Windows investigation skills required by a Security Operations Center (SOC) Analyst.

## Learning Objectives

By completing this week, I studied how to:

- Understand Windows architecture, system processes, services, and important directories.
- Investigate Windows Registry keys and persistence locations.
- Use PowerShell for system and security investigation.
- Understand Active Directory structure, users, groups, computers, and domain concepts.
- Understand Kerberos and NTLM authentication.
- Investigate Windows Security and PowerShell event logs.
- Understand Sysmon and its role in endpoint monitoring.
- Correlate processes, network connections, and authentication events.
- Document findings using a basic SOC investigation workflow.

## Topics Covered

| Day | Topic | Main Focus |
|---|---|---|
| Day 01 | Windows Fundamentals | Windows architecture, processes, services, directories |
| Day 02 | Windows Registry | Registry structure, keys, values, persistence |
| Day 03 | PowerShell | Commands, pipelines, system investigation |
| Day 04 | Active Directory | Domains, users, groups, computers, domain controllers |
| Day 05 | Kerberos and NTLM | Windows authentication protocols |
| Day 06 | Windows Event Logs and Sysmon | Security logs, PowerShell logs, endpoint telemetry |
| Day 07 | Windows SOC Investigation | Evidence correlation and investigation workflow |

## Practical Labs

The following practical investigations were documented:

1. Windows System Reconnaissance
2. Windows Registry Investigation
3. PowerShell Investigation for SOC Analysts
4. Active Directory Investigation
5. Kerberos and NTLM Authentication Analysis
6. Windows Event Log Investigation
7. Windows SOC Investigation and Incident Analysis

Each lab includes its objective, commands, investigation steps, SOC relevance, findings, and environment limitations.

## Tools and Technologies

- Windows 10 Pro
- Windows PowerShell
- Windows Registry Editor
- Windows Event Viewer
- Windows Management Instrumentation (WMI)
- Common Windows networking commands
- Sysmon concepts and event IDs

## Assessment Results

| Assessment | Score |
|---|---:|
| Day 01 – Windows Fundamentals | 20/20 |
| Day 02 – Registry and Persistence | 17/20 |
| Day 03 – PowerShell | 10/10 |
| Day 04 – Active Directory | 10/10 |
| Day 05 – Kerberos and NTLM | 10/10 |
| Day 06 – Event Logs and Sysmon | 10/10 |
| Day 07 – Month 1 Review | 10/10 |
| **Total** | **87/90** |

**Overall Score: 96.67%**

The Registry revision quiz was completed separately and is not included in the original assessment total.

## Environment and Investigation Limitations

The practical work was performed on a Windows 10 Pro, 64-bit workstation.

Some enterprise features could not be demonstrated in the local environment:

- The workstation was configured as a WORKGROUP computer rather than joined to an Active Directory domain.
- No local domain controller was available for live domain authentication and directory investigations.
- Sysmon was not installed or configured during the initial event-log investigation.
- Some domain-specific and Sysmon screenshots therefore remain pending until the required lab environment is configured.

These limitations are documented to distinguish theoretical learning from evidence collected in a live environment.

## Repository Structure

```text
Week-04-Windows-Active-Directory/
│
├── Notes/
├── Practical-Labs/
├── Screenshots/
├── Quiz/
└── README.md
```

## Screenshots

The `Screenshots/` directory contains visual evidence of practical Windows investigations, including:

- Windows system information and processes
- Registry investigation
- PowerShell commands
- Authentication investigation
- Windows Event Viewer
- Security and PowerShell logs
- SOC investigation and evidence correlation

Screenshots requiring unavailable Active Directory or Sysmon functionality will be added after the relevant lab environment is configured.

## Key Learning Outcome

This week developed my foundational understanding of Windows endpoint investigation. I learned how to examine system processes, Registry locations, PowerShell activity, authentication events, and Windows logs.

These skills provide an important foundation for identifying suspicious endpoint activity and performing structured investigations as a SOC Analyst.

---

**Learning Path:** SOC Analyst Journey  
**Month:** 01  
**Week:** 04  
**Status:** Core learning, quizzes, and lab documentation completed; selected advanced practical evidence pending.
