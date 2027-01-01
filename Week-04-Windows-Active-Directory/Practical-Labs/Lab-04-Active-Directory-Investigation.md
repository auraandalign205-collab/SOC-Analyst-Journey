# Lab 04 – Active Directory Investigation

## 1. Objective

The objective of this lab was to understand Active Directory architecture, domain authentication, user and computer accounts, security groups and centralized administration.

Active Directory is a Microsoft directory service commonly used in enterprise environments to manage identities, computers and network resources.

## 2. Environment

- Operating System: Windows 10 Pro
- System Architecture: 64-bit
- Computer Membership: WORKGROUP
- Domain Controller: Not configured
- Active Directory PowerShell Module: Not available

## 3. Tools and Technologies Studied

- Active Directory Domain Services (AD DS)
- Windows PowerShell
- Active Directory Users and Computers
- Domain Controllers
- Organizational Units (OUs)
- Group Policy Objects (GPOs)
- Active Directory security groups

## 4. Environment Verification

### Task 1 – Check Computer Domain Membership

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain
```

Purpose:
- Identify the computer's domain or workgroup.
- Determine whether the machine is domain-joined.

### Task 2 – Check Active Directory PowerShell Module

```powershell
Get-Module -ListAvailable ActiveDirectory
```

Purpose:
- Check whether the Active Directory PowerShell module is available.

### Task 3 – Check Current Computer Identity

```powershell
hostname
whoami
```

Purpose:
- Identify the local computer.
- Identify the currently logged-in account.

## 5. Active Directory Concepts Studied

### Domain Controller

A Domain Controller provides centralized Active Directory authentication and directory services.

### Users and Groups

Active Directory user accounts represent identities, while security groups simplify permission management.

### Organizational Units

OUs organize directory objects and provide a structure for applying administrative delegation and Group Policy.

### Group Policy

Group Policy allows administrators to centrally configure security and system settings across domain-connected computers.

### Computer Accounts

Domain-joined computers have corresponding computer accounts in Active Directory.

## 6. Findings and Analysis

The environment verification showed that the Windows 10 Pro workstation was configured as a workgroup computer rather than an Active Directory domain member.

The Active Directory PowerShell module was also unavailable.

Consequently, genuine domain-user enumeration, domain-group investigation, computer-account investigation and group-membership verification could not be performed in this environment.

The Active Directory concepts were studied theoretically, and the required practical commands and investigation procedures were identified for a future domain-controller lab.

## 7. SOC Relevance

Active Directory knowledge helps SOC analysts:

1. Investigate suspicious domain accounts.
2. Identify unexpected group membership changes.
3. Review privileged account activity.
4. Investigate suspicious computer accounts.
5. Understand domain authentication.
6. Detect potential privilege escalation and account compromise.

## 8. Planned Screenshots

The following screenshots remain pending until a genuine Active Directory lab is configured:

1. `14-Active-Directory-Domain-Information.png`
2. `15-Active-Directory-Users-and-Groups.png`
3. `16-Active-Directory-Computer-Investigation.png`
4. `17-Active-Directory-Group-Membership.png`

## 9. Limitations

This practical exercise was limited by the absence of an Active Directory Domain Controller.

The workstation was not domain-joined, and no live domain environment was available for testing.

These limitations will be addressed by creating a separate Windows Server virtual machine configured with Active Directory Domain Services and a domain-joined Windows client.

## 10. Conclusion

This lab established an understanding of Active Directory structure and its importance in enterprise security.

Although live domain investigations were not completed, the environment verification identified the exact requirements for building a functional Active Directory lab.

Further practical testing will be performed after the domain environment is configured.
