# Day 04 — Linux Users, Groups and Sudo
## Week 03: Linux for SOC Analysts

---

# 1. Learning Objectives

The purpose of this lesson is to understand how Linux manages user accounts, groups and administrative privileges.

By the end of this lesson, I should be able to:

- Understand Linux user accounts.
- Differentiate between ordinary users and the root user.
- Understand user IDs (UIDs).
- Understand primary and supplementary groups.
- Identify user and group information.
- Understand important account-management files.
- Explain how Linux authentication works at a basic level.
- Understand the purpose of `sudo`.
- Differentiate between `su` and `sudo`.
- Understand user and group management commands.
- Identify suspicious account and privilege changes.
- Apply account investigation knowledge to SOC operations.

# 2. Understanding Linux Users

Linux is a multi-user operating system. This means multiple user accounts can exist on the same system, and different users can have different permissions.

A user account identifies an individual or service interacting with the operating system.

Each account has information such as:

- Username.
- User ID (UID).
- Primary group.
- Supplementary groups.
- Home directory.
- Login shell.
- Authentication information.

Linux uses user identities and permissions to control access to files, directories and system resources.

## 2.1 Why Does Linux Need User Accounts?

User accounts help:

1. Identify who is accessing the system.
2. Control access to files and directories.
3. Separate user activities.
4. Assign administrative privileges.
5. Maintain accountability.
6. Protect system resources.

**SOC importance:** User-account information helps analysts investigate unauthorized access, suspicious logins and privilege escalation.

# 3. Types of Linux User Accounts

Linux systems commonly have three broad categories of accounts.

## 3.1 Root User

The root user is the superuser account in Linux.

It normally has UID `0` and has extensive administrative privileges.

The root user can perform tasks such as:

- Installing and removing software.
- Managing user accounts.
- Changing system configurations.
- Managing services.
- Accessing protected files.
- Changing file ownership and permissions.

The root user's home directory is normally:

`/root`

Important: Root privileges are powerful and should be used carefully.

## 3.2 Ordinary Users

Ordinary users are accounts intended for people who use the system.

They normally have limited permissions and cannot automatically perform every administrative operation.

Examples:

- `student`
- `analyst`
- `developer`

An ordinary user's home directory is commonly located under:

`/home`

For example:

`/home/student`

## 3.3 System Users

System accounts are commonly used by operating-system services and applications.

They may be associated with services such as:

- Web servers.
- Database services.
- Logging services.
- Background applications.

System accounts often have restricted login shells or other restrictions to prevent ordinary interactive access.

Not every system account is intended for a human user.

**SOC importance:** Unexpected interactive access to a service account may deserve investigation.

# 4. User ID (UID)

Every Linux user account is associated with a numeric identifier called a UID.

The operating system uses UIDs internally to identify users.

### Common UID Categories

| UID | Common Meaning |
|---|---|
| `0` | Root user |
| `1–999` | Commonly reserved for system or service accounts on many distributions |
| `1000+` | Commonly used for ordinary users on many distributions |

Important: UID ranges vary by Linux distribution and configuration. These ranges are common conventions, not universal rules.

## 4.1 Why Are UIDs Important?

Usernames are labels that people can understand, while the operating system uses numeric UIDs for identity and access decisions.

For example, a file owned by UID `1000` is associated with whichever account currently has that UID.

**SOC relevance:** An analyst should examine both usernames and UIDs when investigating account changes or unusual ownership.

# 5. Identifying the Current User

Linux provides commands to identify the user currently operating in a shell.

## 5.1 `whoami`

Purpose: Displays the effective username of the current process.

Syntax:

`whoami`

Example output:

`student`

This means the current effective user is `student`.

## 5.2 `id`

Purpose: Displays user and group identity information.

Syntax:

`id`

Example output:

`uid=1000(student) gid=1000(student) groups=1000(student),27(sudo)`

Explanation:

| Field | Meaning |
|---|---|
| `uid=1000` | User ID |
| `student` | Username |
| `gid=1000` | Primary group ID |
| `groups` | Supplementary group memberships |

To inspect a specific account:

`id student`

## 5.3 `groups`

Purpose: Displays the groups to which a user belongs.

Example:

`groups`

To check a specific account:

`groups student`

**SOC importance:** Group membership can determine whether a user has access to administrative or sensitive resources.

# 6. Important Linux User Information Files

Linux stores local account information in important system files.

These files are useful during system administration and security investigations.

## 6.1 `/etc/passwd`

Purpose: Stores local user-account information.

View it using:

`cat /etc/passwd`

Example entry:

`student:x:1000:1000:Student User:/home/student:/bin/bash`

### Understanding the Fields

The fields are separated by colons (`:`).

| Field | Example | Meaning |
|---|---|---|
| Username | `student` | Account name |
| Password placeholder | `x` | Password information is stored separately |
| UID | `1000` | User ID |
| GID | `1000` | Primary group ID |
| Comment | `Student User` | Account description |
| Home directory | `/home/student` | User's home directory |
| Login shell | `/bin/bash` | Configured login shell |

Important:

The `x` does not contain the user's password. It indicates that password information is maintained in a separate protected file on traditional shadow-password systems.

Not every entry in `/etc/passwd` represents an ordinary human user.

## 6.2 `/etc/shadow`

Purpose: Stores protected password information and password-aging details for local accounts on systems using shadow passwords.

View access is normally restricted.

Example command:

`sudo cat /etc/shadow`

This file may contain:

- Username.
- Password hash or account-locking marker.
- Last password-change date.
- Minimum password age.
- Maximum password age.
- Warning period.
- Inactivity period.
- Account expiration information.

Important security points:

- Password hashes are not plaintext passwords.
- Access to `/etc/shadow` must be restricted.
- Do not share or publish its contents.
- Account authentication can also depend on external identity services or other mechanisms.

## 6.3 `/etc/group`

Purpose: Stores local group information.

View it using:

`cat /etc/group`

Example entry:

`analysts:x:1001:student,admin`

### Understanding the Fields

| Field | Meaning |
|---|---|
| `analysts` | Group name |
| `x` | Group password placeholder |
| `1001` | Group ID (GID) |
| `student,admin` | Listed supplementary group members |

## 6.4 `/etc/gshadow`

Purpose: Stores protected group information, including administrative membership information and group-password fields where configured.

It is normally restricted to privileged users.

Example inspection command:

`sudo cat /etc/gshadow`

Treat its contents as sensitive system information.

# 7. Understanding Linux Groups

A group is a collection of user accounts.

Groups simplify permission management by allowing multiple users to share access to resources.

For example, an organization may create groups such as:

- `analysts`
- `developers`
- `administrators`
- `security-team`

A directory can be owned by a group so that authorized group members can access it according to its permissions.

## 7.1 Primary Group

Every user normally has a primary group.

The primary group is the default group identity associated with the user's processes and newly created files, subject to system configuration.

## 7.2 Supplementary Groups

A user can belong to additional groups.

These are called supplementary groups.

They provide access to resources beyond those associated with the primary group.

Example:

A user may have:

- Primary group: `student`
- Supplementary group: `sudo`
- Supplementary group: `analysts
