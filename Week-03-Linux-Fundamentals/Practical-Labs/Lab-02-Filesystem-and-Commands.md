# Lab 02 — Linux Filesystem and Essential Commands

## 1. Lab Overview

| Field | Details |
|---|---|
| Lab Number | 02 |
| Lab Title | Linux Filesystem and Essential Commands |
| Operating System | Kali Linux |
| Category | Linux Fundamentals / File System Investigation |
| Difficulty | Beginner |
| Focus | Directory navigation, file management, and file inspection |

## 2. Objective

The objective of this lab was to understand the Linux filesystem structure and practice essential commands for navigating, listing, creating, and inspecting files and directories.

The lab focused on:

- Exploring the Linux root directory.
- Understanding directory navigation.
- Identifying hidden files.
- Creating files and directories.
- Inspecting file types and metadata.
- Understanding why filesystem investigation matters to SOC Analysts.

## 3. Tools and Commands Used

| Command | Purpose |
|---|---|
| `ls /` | Lists directories in the root filesystem |
| `ls -lah /` | Displays detailed directory information, including hidden entries |
| `pwd` | Displays the current working directory |
| `cd` | Changes the current directory |
| `mkdir` | Creates a directory |
| `touch` | Creates an empty file or updates timestamps |
| `ls -la` | Lists files, including hidden files |
| `file` | Identifies a file's type |
| `stat` | Displays detailed file metadata |

## 4. Practical Procedure

### Task 1 — Explore the Linux Root Directory

Commands executed:

```bash
ls /
ls -lah /
```

**Purpose:**

The root directory `/` is the starting point of the Linux filesystem hierarchy.

These commands were used to inspect the main directories and their metadata.

Important directories include:

| Directory | Purpose |
|---|---|
| `/home` | Regular users' home directories |
| `/etc` | System configuration files |
| `/var` | Variable data, including logs |
| `/tmp` | Temporary files |
| `/usr` | User applications and supporting files |
| `/bin` | Essential user command binaries, depending on system layout |
| `/root` | Root user's home directory |

**Security Relevance:**

Understanding standard filesystem locations helps analysts identify where configuration files, logs, applications, and user data are stored.

### Task 2 — Practice Directory Navigation

Commands executed:

```bash
pwd
cd /var/log
pwd
cd ~
pwd
```

**Purpose:**

- `pwd` identifies the current working directory.
- `cd /var/log` navigates to the log directory.
- `cd ~` returns to the current user's home directory.

**Security Relevance:**

SOC Analysts frequently navigate between system directories when investigating logs, configuration files, and suspicious files.

### Task 3 — Create Files and Directories

Commands executed during practice:

```bash
mkdir practice
touch practice/test.txt
ls -lah practice/
```

**Purpose:**

- `mkdir` creates a directory named `practice`.
- `touch` creates an empty file named `test.txt`.
- `ls -lah` verifies the directory contents.

**Security Relevance:**

Analysts should understand normal file and directory operations so they can recognize unexpected file creation during investigations.

### Task 4 — Identify Hidden Files and Inspect File Information

Commands executed:

```bash
ls -la
file /etc/passwd
stat /etc/passwd
```

**Purpose:**

- `ls -la` displays normal and hidden directory entries.
- `file` identifies the type of a specified file.
- `stat` displays file metadata.

File metadata can include:

- File type.
- File size.
- Permissions.
- Ownership.
- Access time.
- Modification time.
- Change time.

**Security Relevance:**

Hidden files and unexpected file metadata can provide useful investigation leads. File timestamps and ownership may help establish when a file was accessed or modified.

## 5. Observations and Findings

During this lab, the following activities were performed:

| Investigation Area | Observation |
|---|---|
| Root Filesystem | Main Linux directories were inspected |
| Directory Navigation | Movement between directories was practiced |
| Working Directory | Current directory was verified using `pwd` |
| File Creation | A practice directory and empty file were created |
| Hidden Files | Hidden entries were displayed using `ls -la` |
| File Identification | `/etc/passwd` was inspected using `file` |
| File Metadata | Metadata for `/etc/passwd` was examined using `stat` |

### Important Learning

Linux filenames beginning with a dot (`.`) are treated as hidden entries by common directory-listing tools.

For example:

```bash
ls -la
```

shows hidden entries that a normal `ls` listing may not display.

## 6. SOC Analyst Perspective

Filesystem investigation is an important part of Linux security monitoring.

A SOC Analyst may investigate:

- Unexpected files in system directories.
- Unfamiliar hidden files.
- Suspicious files in temporary directories.
- Unexpected file ownership or permissions.
- Recently modified configuration files.
- Unusual file metadata.

### Real-World Application

If a security alert reports a suspicious file on a Linux server, an analyst may use:

```bash
ls -lah /path/to/directory
```

to inspect the directory,

```bash
file suspicious_file
```

to identify the file type, and:

```bash
stat suspicious_file
```

to examine its metadata.

These commands provide initial evidence before deeper analysis.

**Important:** A hidden file or unusual timestamp is not automatically malicious. Additional evidence is required.

## 7. Key Learning Outcomes

After completing this lab, I learned:

- How to explore the Linux root filesystem.
- How to navigate between directories.
- How to identify the current working directory.
- How to create directories and files.
- How to display hidden files.
- How to identify file types.
- How to inspect file metadata.
- Why filesystem knowledge is important during SOC investigations.

## 8. Conclusion

This lab introduced the Linux filesystem hierarchy and essential file-management commands.

I practiced directory navigation, file creation, hidden-file inspection, file identification, and metadata analysis.

These skills provide a foundation for investigating suspicious files, unexpected system changes, and filesystem activity during security incidents.

**Lab 02 Status:** Filesystem navigation and essential command exercises completed and documented.

## 9. Evidence

Screenshots for this lab are stored in the Week 03 Screenshots directory.

| Screenshot | Description |
|---|---|
| `05-linux-filesystem-structure.png` | Linux root filesystem structure |
| `06-directory-navigation.png` | Directory navigation using `pwd` and `cd` |
| `07-file-and-directory-management.png` | File and directory creation |
| `08-hidden-files-and-file-information.png` | Hidden files and file information inspection |

If the file-information screenshot was split into multiple captures, include both parts under the same evidence entry.
