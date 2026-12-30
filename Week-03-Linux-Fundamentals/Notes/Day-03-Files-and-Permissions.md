# Day 03 — Linux Files, Directories and Permissions
## Week 03: Linux for SOC Analysts

---

# 1. Learning Objectives

The purpose of this lesson is to understand how Linux manages files, directories, ownership and access permissions.

By the end of this lesson, I should be able to:

- Understand Linux file and directory management.
- Create, copy, move and delete files.
- Create and remove directories.
- Understand Linux file types.
- Identify file ownership.
- Understand read, write and execute permissions.
- Differentiate between user, group and others.
- Understand symbolic and numeric permission notation.
- Explain how `chmod`, `chown` and `chgrp` work.
- Understand special permissions.
- Identify security risks caused by incorrect permissions.
- Apply file-permission knowledge to SOC investigations.

# 2. Understanding Linux Files and Directories

Linux organizes information using files and directories.

A **file** stores information, such as text, configuration, scripts, logs or application data.

A **directory** is used to organize files and other directories.

Examples of Linux files include:

- Text files.
- Configuration files.
- Log files.
- Executable programs.
- Shell scripts.
- System files.

Examples of directories include:

- `/home`
- `/etc`
- `/var`
- `/tmp`
- `/root`

## 2.1 Linux Filesystem Characteristics

Important characteristics include:

1. Linux uses a hierarchical filesystem structure.
2. The filesystem begins at `/`.
3. File and directory names are generally case-sensitive.
4. Files can have hidden names beginning with a dot.
5. Access is controlled through permissions and ownership.
6. Different filesystem types may be used for different storage devices.

### Example: Case Sensitivity

These names are different:

- `report.txt`
- `Report.txt`
- `REPORT.txt`

Linux treats them as separate filenames.

## 2.2 File Extensions

A file extension is the suffix after a filename's final dot.

Examples:

- `report.txt`
- `script.sh`
- `image.png`
- `config.conf`

Linux does not depend exclusively on file extensions to identify file types.

A file named `script.txt` could contain executable script content, while a file named `program.sh` might not actually be a valid shell script.

The content and file metadata matter more than the extension alone.

# 3. Essential File and Directory Commands

## 3.1 `touch` — Create an Empty File

Purpose: Creates an empty file if it does not already exist.

Syntax:

`touch filename`

Example:

`touch notes.txt`

This creates an empty file named `notes.txt` in the current directory if it does not exist.

If the file already exists, `touch` normally updates its access and modification timestamps.

SOC relevance:

An analyst may use `touch` to create a temporary investigation note or test file. However, unexpected timestamp changes can also be relevant during forensic investigations.

## 3.2 `mkdir` — Create a Directory

Purpose: Creates a new directory.

Syntax:

`mkdir directory_name`

Example:

`mkdir SOC-Lab`

Creates a directory named `SOC-Lab`.

### Creating Nested Directories

Use the `-p` option:

`mkdir -p SOC-Lab/Logs/Archive`

This creates the required parent directories if they do not already exist.

Without `-p`, creating nested directories may fail if the parent directory is missing.

## 3.3 `cp` — Copy Files and Directories

Purpose: Copies files or directories.

Syntax:

`cp source destination`

Example:

`cp notes.txt backup.txt`

Copies `notes.txt` into a new file named `backup.txt`.

### Copying a File into a Directory

`cp notes.txt /tmp/`

Copies the file into `/tmp`.

### Copying Directories

Use `-r` for recursive directory copying:

`cp -r SOC-Lab SOC-Lab-Backup`

This copies the directory and its contents.

Important: Copying can create duplicate data. During an investigation, preserve the original evidence and follow the organization's evidence-handling procedure.

## 3.4 `mv` — Move or Rename Files

Purpose: Moves files and directories or renames them.

Syntax:

`mv source destination`

Example — Rename a file:

`mv old.txt new.txt`

Example — Move a file:

`mv report.txt /tmp/`

Example — Rename a directory:

`mv SOC-Lab SOC-Investigation`

SOC relevance:

Unexpected file movements or renaming may be relevant when investigating suspicious activity, but the command alone does not prove malicious behaviour.

## 3.5 `rm` — Remove Files

Purpose: Deletes files.

Syntax:

`rm filename`

Example:

`rm old.txt`

Removes the file named `old.txt`.

### Important Options

| Option | Purpose |
|---|---|
| `-i` | Asks for confirmation before removal |
| `-f` | Forces removal without prompting |
| `-r` | Removes directories and their contents recursively |

Examples:

`rm -i old.txt`

Prompts before removing the file.

`rm -r old-folder`

Removes a directory and its contents recursively.

**Security warning:** Be extremely careful with recursive and forced deletion. Incorrect commands can destroy important data. Do not use destructive commands on production systems without authorization.

## 3.6 `rmdir` — Remove Empty Directories

Purpose: Removes an empty directory.

Example:

`rmdir empty-folder`

It will fail if the directory is not empty.

## 3.7 `file` — Identify File Type

Purpose: Identifies a file's type by examining its contents and file signatures.

Syntax:

`file filename`

Example:

`file /etc/passwd`

The command reports the type of the specified file.

Another example:

`file script.sh`

This can help determine whether a file contains text, a script or another file format.

SOC relevance:

Analysts can use `file` to inspect suspicious files without relying only on their filenames or extensions.

## 3.8 `stat` — Display File Metadata

Purpose: Displays detailed metadata about a file or directory.

Syntax:

`stat filename`

Example:

`stat /etc/passwd`

Information may include:

- File type.
- File size.
- Permissions.
- Owner and group IDs.
- Inode number.
- Access time.
- Modification time.
- Change time.

### Important Timestamps

| Timestamp | Meaning |
|---|---|
| atime | Last access time |
| mtime | Last content modification time |
| ctime | Last inode status change time |

Important distinction:

- `mtime` records the last modification of file content.
- `ctime` records the last change to inode metadata, such as permissions or ownership, and can also change when file content changes.
- `atime` records file access, subject to filesystem mount behaviour and timestamp policies.

Linux `ctime` does not mean file creation time.

**SOC importance:** File timestamps can help establish a timeline, but they must be interpreted carefully. They can be affected by normal operations and may be manipulated.

# 4. Listing and Inspecting Files

## 4.1 `ls -l`

Displays detailed information about files and directories.

Example:

`ls -l`

Possible output:

`-rw-r--r-- 1 user user 1024 Dec 30 report.txt`

This output contains:

- File type and permissions.
- Link count.
- Owner.
- Group.
- File size.
- Modification date.
- Filename.

## 4.2 `ls -la`

Displays detailed information, including hidden files and directories.

Example:

`ls -la`

This is useful for identifying hidden configuration files and unexpected entries.

## 4.3 `ls -lah`

Displays detailed listings with human-readable file sizes.

Example:

`ls -lah /var/log`

This helps an analyst inspect log-directory contents.

# 5. Linux File Types

Linux supports different file types.

The first character in a long `ls -l` listing generally identifies the file type.

| Symbol | File Type | Description |
|---|---|---|
| `-` | Regular file | Stores data, text or executable content |
| `d` | Directory | Contains file and directory entries |
| `l` | Symbolic link | References another filesystem path |
| `c` | Character device | Provides character-based device access |
| `b` | Block device | Provides block-based device access |
| `p` | Named pipe | Supports communication between processes |
| `s` | Socket | Supports communication between processes |

### 5.1 Regular Files

Examples:

- Text files.
- Configuration files.
- Log files.
- Scripts.

### 5.2 Directories

Directories organize filesystem entries.

A directory has its own permissions, which control access to its contents and traversal through it.

### 5.3 Symbolic Links

A symbolic link is a reference to another path.

It can point to a file or directory.

A symbolic link may become broken if its target is moved or deleted.

SOC relevance:

Unexpected links may redirect users or processes to unusual locations, so they can be worth investigating.

### 5.4 Device Files

Linux represents many hardware devices through special files under `/dev`.

Examples include device entries for storage and terminals.

### 5.5 Named Pipes and Sockets

These special file types support communication between processes.

They are important to understand when investigating application and service behaviour.

# 6. Understanding Linux Permissions

Linux permissions
