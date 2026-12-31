# Day 04 – Active Directory Fundamentals

## 1. Introduction to Active Directory

Active Directory (AD) is Microsoft's directory service used in Windows domain environments to centrally manage users, computers, groups, and other network resources.

Organizations use Active Directory to manage authentication, authorization, access permissions, and security policies.

From a Security Operations Center (SOC) perspective, Active Directory is important because attackers may target domain accounts, privileged groups, and domain controllers to gain access to organizational systems.

### Main Functions of Active Directory

- Centralized user and computer management
- Authentication and authorization
- Group and permission management
- Security policy management
- Centralized access control
- Domain resource management

## 2. Domain Controller (DC)

A Domain Controller is a Windows Server running Active Directory Domain Services (AD DS).

It provides directory services and handles domain authentication.

When a domain user logs in to a computer joined to the domain, the computer can contact a Domain Controller to verify the user's credentials.

### Main Responsibilities

- Authenticate domain users and computers
- Store and manage directory information
- Apply and support domain policies
- Manage domain security information
- Support access to domain resources

**SOC relevance:** Domain Controllers are high-value systems. Unauthorized access, suspicious account changes, and unusual authentication activity involving a DC require careful investigation.

## 3. Active Directory Domain

A domain is a logical administrative boundary containing users, computers, groups, and other directory objects managed through Active Directory.

Example:

`company.local`

An organization may use a domain to centrally manage employee accounts and company computers.

### Domain Benefits

- Centralized administration
- Shared authentication services
- Centralized policy management
- Controlled access to resources
- Easier account management

## 4. Organizational Unit (OU)

An Organizational Unit is a container within an Active Directory domain.

It helps administrators organize directory objects, delegate administration, and apply Group Policy Objects.

Example organizational structure:

- Company
  - HR
  - Finance
  - IT
  - Security
  - Employees

Each OU can contain users, computers, and groups.

### SOC relevance

An analyst may investigate unexpected user or computer placement, suspicious administrative changes, or unauthorized changes to OU-linked policies.

## 5. Active Directory Tree

An Active Directory tree is a collection of related domains that share a contiguous DNS namespace.

Example:

- `company.local`
- `sales.company.local`
- `support.company.local`

These domains form a related namespace hierarchy.

## 6. Active Directory Forest

A forest is the top-level logical structure in Active Directory.

It contains one or more domain trees that share important directory components, including a common schema and configuration.

### Important Forest Concepts

- A forest can contain multiple domain trees.
- Domains within a forest share the forest schema.
- The forest establishes important directory-wide relationships and trust boundaries.
- Forest-level administration has broad security impact.

**SOC relevance:** Compromise of highly privileged forest-level accounts can affect multiple domains and systems.

## 7. Group Policy Object (GPO)

A Group Policy Object is a collection of configuration settings used to manage users and computers centrally.

Administrators use Group Policy to enforce security and system configurations.

### Common GPO Settings

- Password policies
- Account lockout policies
- Windows Firewall settings
- Software restrictions
- Security configurations
- Desktop and user settings
- Audit policies

GPOs can be linked to sites, domains, and Organizational Units.

### SOC relevance

Unexpected changes to security-related Group Policies may weaken organizational defenses or affect many computers.

## 8. Security Identifier (SID)

A Security Identifier is a unique value used by Windows to identify a security principal, such as a user or group.

Windows uses SIDs when applying permissions and controlling access to resources.

### Important SID Facts

- Each security principal has a SID.
- Windows uses SIDs to identify accounts in access control.
- Renaming an account normally does not change its SID.
- A deleted account's SID is not normally reassigned to a new account.

**SOC relevance:** SID information helps analysts investigate account identity, permissions, and security-related changes.

## 9. NTDS.dit – Active Directory Database

`NTDS.dit` is the main Active Directory database file stored on Domain Controllers.

Default location:

`C:\Windows\NTDS\NTDS.dit`

It contains directory information about users, groups, computers, and other AD objects.

It also contains protected credential-related data.

### Why Is NTDS.dit Important?

Attackers who gain highly privileged access to a Domain Controller may attempt to obtain sensitive information from the AD database.

This can create a serious organizational security risk.

**SOC relevance:** Unauthorized access to the database, suspicious directory replication activity, and unexpected access to Domain Controller files require investigation.

## 10. SYSVOL

SYSVOL is a shared directory on Domain Controllers used to distribute important domain files.

It commonly stores:

- Group Policy files
- Logon scripts
- Related policy information

Default location:

`C:\Windows\SYSVOL`

SYSVOL helps distribute policy and script information across domain systems.

**SOC relevance:** Unauthorized modifications to scripts or policy files may affect multiple domain computers and should be investigated.

## 11. Important Active Directory Ports

Active Directory environments use several network ports for directory, authentication, and file-sharing services.

| Port | Protocol | Service |
|---|---|---|
| 53 | TCP/UDP | DNS |
| 88 | TCP/UDP | Kerberos |
| 389 | TCP/UDP | LDAP |
| 445 | TCP | SMB |
| 636 | TCP | LDAPS |
| 3268 | TCP | Global Catalog |
| 3269 | TCP | Global Catalog over SSL/TLS |

Additional ports may be required for services such as Active Directory replication and remote administration.

**SOC relevance:** Analysts should understand expected domain traffic and investigate unusual connections based on the source, destination, account, and business context.

## 12. Authentication and Authorization in Active Directory

Authentication verifies the identity of a user or computer.

Authorization determines what that authenticated identity is allowed to access.

Example:

- Authentication: An employee successfully logs in using their domain account.
- Authorization: The employee is allowed to access the HR shared folder but not restricted finance resources.

Active Directory works with Windows security mechanisms to support both processes.

## 13. Important Active Directory Security Concepts

### Domain Admins

A highly privileged domain security group.

Members generally have extensive administrative privileges within the domain.

### Enterprise Admins

A highly privileged group associated with forest-wide administration in a multi-domain forest.

### Domain Users

A built-in group commonly containing regular domain user accounts.

### Privileged Account Monitoring

SOC analysts should monitor:

- Unexpected privileged group membership changes
- Unusual Domain Admin logons
- New privileged accounts
- Suspicious account enablement
- Unexpected changes to Group Policy
- Unusual Domain Controller activity

## 14. Active Directory Investigation Workflow

When investigating suspicious Active Directory activity:

1. Identify the affected user or computer account.
2. Determine which Domain Controller handled the activity.
3. Review authentication events.
4. Examine account creation and modification events.
5. Check privileged group membership.
6. Review Group Policy changes.
7. Investigate unusual LDAP, SMB, or Kerberos activity.
8. Correlate timestamps and source systems.
9. Preserve evidence.
10. Document findings and escalate when necessary.

## 15. Key Takeaways

- Active Directory centrally manages domain users, computers, groups, and resources.
- A Domain Controller provides directory and authentication services.
- A domain is a logical administrative boundary.
- OUs organize directory objects and support delegated administration and GPO application.
- A tree contains related domains with a contiguous DNS namespace.
- A forest contains one or more domain trees sharing important directory components.
- GPOs centrally manage user and computer settings.
- SIDs uniquely identify security principals.
- NTDS.dit is the main Active Directory database.
- SYSVOL distributes Group Policy files and scripts.
- Domain Controllers are high-value assets and require strong protection.

## Conclusion

Active Directory is a critical component of enterprise Windows security. Understanding its structure, authentication, permissions, policies, and database helps SOC analysts investigate suspicious account activity, privilege changes, and potential domain compromise.
