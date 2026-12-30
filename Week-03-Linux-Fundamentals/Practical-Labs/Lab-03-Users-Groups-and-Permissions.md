# Lab 03 — Linux Users, Groups and Permissions

## 1. Lab Overview

| Field | Details |
|---|---|
| Lab Number | 03 |
| Lab Title | Linux Users, Groups and Permissions |
| Operating System | Kali Linux |
| Category | Linux Security / Access Control |
| Difficulty | Beginner |
| Focus | User identification, group membership, and file permissions |

## 2. Objective

The objective of this lab was to understand Linux user accounts, group membership, and file permissions.

These concepts are important because Linux uses users, groups, and permissions to control access to system resources.

The lab focused on:

- Identifying the current Linux user.
- Inspecting user identity and group membership.
- Exploring Linux user information.
- Examining group information.
- Understanding file ownership and permissions.
- Practicing permission changes using `chmod`.

## 3. Tools and Commands Used

| Command | Purpose |
|---|---|
| `whoami` | Displays the current username |
| `id` | Displays user and group IDs |
| `groups` | Displays group membership |
| `cat /etc/passwd` | Displays user account information |
| `getent passwd` | Retrieves user account records |
| `cat /etc/group` | Displays group information |
| `ls -l` | Displays file permissions and ownership |
| `stat` | Displays detailed file metadata |
| `touch` | Creates a file |
| `chmod` | Changes file permissions |

## 4. Practical Procedure

### Task 1 — Identify Current User and Identity

Commands executed:

```bash
whoami
id
groups
```

**Purpose:**

- `whoami` identifies the current user.
- `id` displays the user's UID, primary GID, and supplementary groups.
- `groups` displays the groups associated with the current account.

**Security Relevance:**

SOC Analysts must understand which account is active and what permissions it may have.

Unexpected administrative group membership may indicate excessive privileges or possible privilege escalation.

### Task 2 — Investigate Linux User Information

Commands executed:

```bash
cat /etc/passwd
getent passwd
```

**Purpose:**

The `/etc/passwd` file contains account information such as:

- Username.
- User ID (UID).
- Primary group ID (GID).
- Account description.
- Home directory.
- Login shell.

`getent passwd` retrieves user account records through the system's configured account databases.

**Security Relevance:**

Analysts can inspect user accounts to identify unfamiliar accounts, unexpected login shells, and unusual account configurations.

**Important:** `/etc/passwd` normally contains account metadata, not users' actual password hashes.

### Task 3 — Investigate Group Information

Commands executed:

```bash
cat /etc/group
groups
```

The following command can also inspect a specific user's groups:

```bash
groups username
```

Replace `username` with the account being investigated.

**Purpose:**

Linux groups allow administrators to assign permissions to multiple users.

The `/etc/group` file contains group names, GIDs, and supplementary group membership information.

**Security Relevance:**

Unexpected membership in privileged groups may provide users with additional access to sensitive resources.

Examples of groups worth understanding include:

- `sudo` — commonly grants administrative command privileges through sudo configuration.
- `adm` — may provide access to certain system logs.
- `docker` — can provide powerful access to the host, depending on configuration.

### Task 4 — Investigate File Permissions

Commands executed:

```bash
ls -l
stat filename
```

Replace `filename` with the file being inspected.

**Purpose:**

`ls -l` displays file permissions, ownership, file size, and modification time.

`stat` provides more detailed metadata.

Example permission format:

```text
-rwxr-xr--
```

The permission sections represent:

| Section | Meaning |
|---|---|
| First character | File type |
| Next three characters | Owner permissions |
| Next three characters | Group permissions |
| Last three characters | Other users' permissions |

Permission symbols:

| Symbol | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |
| `-` | Permission not granted |

### Task 5 — Practice Changing Permissions

Commands executed:

```bash
touch test.sh
chmod 755 test.sh
ls -l test.sh
```

**Purpose:**

- `touch` creates an empty file.
- `chmod 755` changes its permissions.
- `ls -l` verifies the resulting permissions.

The numeric permission value `755` represents:

| Category | Numeric Value | Permissions |
|---|---:|---|
| Owner | 7 | Read, write, execute |
| Group | 5 | Read, execute |
| Others | 5 | Read, execute |

The calculation is:

- Read = 4
- Write = 2
- Execute = 1

Therefore:

- 7 = 4 + 2 + 1
- 5 = 4 + 1

**Security Relevance:**

Incorrect permissions may expose sensitive files or allow unauthorized users to modify executable files.

## 5. Observations and Findings

During this lab, the following activities were performed:

| Investigation Area | Observation |
|---|---|
| Current User | Active username was identified |
| User Identity | UID, GID, and group membership were inspected |
| User Accounts | `/etc/passwd` and `getent passwd` were examined |
| Group Information | Linux group records were inspected |
| File Permissions | Permission strings and ownership were examined |
| Permission Modification | A practice file was assigned permission mode `755` |
| Verification | Updated file permissions were checked using `ls -l` |

### Important Learning

Linux permissions help protect system files and resources.

A file with unnecessarily broad write permissions may allow unauthorized modification.

For example, a sensitive executable that can be modified by ordinary users may create a security risk.

## 6. SOC Analyst Perspective

User and permission investigation is essential for detecting unauthorized access and privilege escalation.

A SOC Analyst may investigate:

- Unexpected user accounts.
- Suspicious group membership changes.
- Accounts with unnecessary administrative access.
- Unusual login shells.
- Files with overly permissive permissions.
- Unexpected changes to executable files.
- Unauthorized modifications to sensitive resources.

### Real-World Application

If an alert indicates that a user may have received unauthorized privileges, an analyst can inspect:

```bash
id username
```

to examine the user's identity and group membership.

They can inspect account records using:

```bash
getent passwd username
```

And examine sensitive file permissions using:

```bash
ls -l /path/to/file
```

These commands help establish whether account privileges or file permissions appear unusual.

**Important:** An unusual account or permission setting is an investigation lead, not proof of malicious activity.

## 7. Key Learning Outcomes

After completing this lab, I learned:

- How to identify the current Linux user.
- How to inspect UID and GID information.
- How to identify group membership.
- How to inspect user account records.
- How to inspect Linux group records.
- How to understand file permission symbols.
- How to interpret numeric permission values.
- How to change file permissions using `chmod`.
- Why user and permission analysis matters in SOC investigations.

## 8. Conclusion

This lab introduced Linux user accounts, group membership, and file permissions.

I practiced identifying users, examining account and group records, inspecting file ownership, and changing file permissions.

These skills are important for detecting unauthorized account access, excessive privileges, and insecure file configurations.

**Lab 03 Status:** User, group, and permission investigation exercises completed and documented.

## 9. Evidence

Screenshots for this lab are stored in the Week 03 Screenshots directory.

| Screenshot | Description |
|---|---|
| `09-current-user-and-identity.png` | Current user and identity information |
| `10-linux-user-information.png` | User account information |
| `11-group-information.png` | Linux group information |
| `12-file-permissions-analysis.png` | File permissions and metadata |
| `13-chmod-and-permission-testing.png` | Permission modification and verification |
