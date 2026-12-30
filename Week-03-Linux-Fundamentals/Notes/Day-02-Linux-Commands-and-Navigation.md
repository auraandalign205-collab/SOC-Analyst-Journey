# Day 02 — Essential Linux Commands and Navigation
## Week 03: Linux for SOC Analysts

---

# 1. Learning Objectives

The purpose of this lesson is to understand how to interact with a Linux operating system through the command line and navigate its filesystem efficiently.

By the end of this lesson, I should be able to:

- Understand Linux command-line operations.
- Identify the structure of a Linux command.
- Understand the Linux filesystem hierarchy.
- Navigate between directories.
- Identify the current working directory.
- List files and directories.
- Understand hidden files and directories.
- Read basic file contents.
- Understand command options and arguments.
- Access command documentation and help.
- Review previously executed commands.
- Explain how these skills support SOC investigations.

# 2. Understanding the Linux Command Line

## 2.1 What Is the Command Line?

The command line is a text-based interface that allows a user to communicate with an operating system by entering commands.

Instead of clicking graphical buttons, a user types instructions to perform operations.

Examples of command-line tasks include:

- Checking system information.
- Navigating directories.
- Listing files.
- Reading configuration files.
- Searching for information.
- Managing system resources.
- Investigating security events.

Linux administrators and cybersecurity professionals frequently use the command line because it provides direct and flexible system interaction.

## 2.2 What Is a Terminal?

A terminal is an interface through which a user interacts with a command-line environment.

In a graphical Linux desktop, a terminal emulator provides a window where commands can be entered.

Examples include:

- GNOME Terminal.
- Konsole.
- Xfce Terminal.

## 2.3 What Is a Shell?

A shell is a command interpreter that processes commands entered by the user.

It interprets the command and coordinates the requested operation with the operating system.

Common Linux shells include:

| Shell | Description |
|---|---|
| Bash | Bourne Again Shell; widely used in Linux |
| Zsh | An interactive shell with additional customization |
| Fish | A user-friendly interactive shell |
| Dash | A lightweight POSIX-compatible shell |

**Important distinction:**

- Terminal: Provides the interface.
- Shell: Interprets commands.
- Kernel: Manages system resources and hardware.

# 3. Linux Command Structure

A Linux command generally contains three parts:

1. Command name.
2. Options or flags.
3. Arguments.

### General Syntax

`command [options] [arguments]`

Example:

`ls -lah /var/log`

Explanation:

| Part | Meaning |
|---|---|
| `ls` | Command name |
| `-lah` | Command options |
| `/var/log` | Argument specifying the target directory |

Not every command requires options or arguments.

### 3.1 Command Name

The command name identifies the operation to perform.

Examples:

- `pwd`
- `ls`
- `cd`
- `whoami`
- `clear`

### 3.2 Options and Flags

Options modify how a command behaves.

For example:

- `-l` displays detailed information.
- `-a` includes hidden files.
- `-h` displays human-readable file sizes.

Options may be combined when supported by the command.

Example:

`ls -lah`

### 3.3 Arguments

Arguments provide information to a command, such as a file or directory to work with.

Example:

`ls /etc`

Here, `/etc` is the argument.

### 3.4 Case Sensitivity

Linux commands and filenames are generally case-sensitive.

For example:

- `Documents`
- `documents`
- `DOCUMENTS`

These can represent three different names.

The commands `ls` and `LS` are also not necessarily equivalent.

**SOC importance:** Incorrect capitalization can cause investigation commands to fail or target the wrong file.

# 4. Understanding the Linux Filesystem

Linux organizes files and directories in a hierarchical structure.

The filesystem begins at the root directory, represented by `/`.

Unlike Windows, Linux does not organize its filesystem using separate drive letters such as C: and D:.

Instead, storage devices and partitions are made available through directories in a single filesystem hierarchy.

## 4.1 Root Directory (`/`)

The root directory is the top-level directory of the Linux filesystem.

All other directories and files exist beneath it.

Examples:

- `/home`
- `/etc`
- `/var`
- `/tmp`
- `/usr`
- `/root`

**Important:** The root directory `/` is different from the root user's home directory `/root`.

## 4.2 Important Linux Directories

| Directory | Purpose |
|---|---|
| `/` | Top-level root directory |
| `/home` | Home directories of ordinary users |
| `/root` | Home directory of the root user |
| `/etc` | System-wide configuration files |
| `/var` | Variable data such as logs and caches |
| `/var/log` | System and application log files |
| `/tmp` | Temporary files |
| `/usr` | User-space applications, utilities and shared resources |
| `/bin` | Essential user command binaries; may be linked to `/usr/bin` |
| `/sbin` | System administration utilities; may be linked to `/usr/sbin` |
| `/dev` | Device files |
| `/proc` | Virtual filesystem exposing process and kernel information |
| `/sys` | Virtual filesystem exposing device and kernel information |
| `/boot` | Files required for system booting |
| `/mnt` | Common temporary mount point |
| `/media` | Common mount point for removable media |
| `/opt` | Optional application software |

### 4.3 Important Directories for SOC Analysts

**`/var/log`**

This directory commonly contains system and application logs.

SOC Analysts may examine these logs to investigate:

- Authentication activity.
- Service failures.
- System errors.
- Suspicious behaviour.

**`/etc`**

Contains system-wide configuration files.

Analysts may inspect configurations when investigating:

- Unauthorized changes.
- Suspicious service settings.
- Authentication configuration.
- System security settings.

**`/home`**

Contains ordinary users' home directories.

This area may contain user files, scripts and configuration data relevant to an investigation.

**`/tmp`**

Contains temporary files.

Unexpected executable files or scripts in temporary locations may deserve investigation, although their presence alone does not prove malicious activity.

**`/proc`**

Provides information about running processes and kernel-related information through a virtual filesystem.

It is useful when examining live system activity.

# 5. Absolute and Relative Paths

A path identifies the location of a file or directory.

Linux uses two important path types.

## 5.1 Absolute Path

An absolute path starts from the root directory `/`.

Example:

`/var/log/auth.log`

It identifies the location independently of the current working directory.

Other examples:

- `/etc/passwd`
- `/home/user/Documents`
- `/var/log`

## 5.2 Relative Path

A relative path identifies a location based on the current working directory.

Example:

`Documents/notes.txt`

Its meaning depends on where the user currently is.

### 5.3 Important Path Symbols

| Symbol | Meaning |
|---|---|
| `/` | Root directory |
| `~` | Current user's home directory |
| `.` | Current directory |
| `..` | Parent directory |

Examples:

- `cd /` moves to the root directory.
- `cd ~` moves to the current user's home directory.
- `cd ..` moves one directory upward.
- `cd .` refers to the current directory.

# 6. Essential Linux Navigation Commands

## 6.1 `pwd` — Print Working Directory

Purpose: Displays the full path of the current working directory.

Syntax:

`pwd`

Example output:

`/home/user`

Explanation:

If the terminal displays `/home/user`, the current working directory is the user's home directory.

**SOC application:** Helps an analyst confirm their location before examining files or running commands.

## 6.2 `ls` — List Directory Contents

Purpose: Displays files and directories.

Syntax:

`ls [options] [directory]`

Important options:

| Option | Purpose |
|---|---|
| `-l` | Long listing with detailed information |
| `-a` | Shows all entries, including hidden files |
| `-h` | Human-readable file sizes when used with a suitable listing |
| `-R` | Lists directory contents recursively |
| `-t` | Sorts entries by modification time |

Examples:

`ls`

Lists the current directory.

`ls /etc`

Lists the contents of `/etc`.

`ls -l`

Displays detailed file information.

`ls -a`

Displays hidden entries.

`ls -lah`

Displays detailed information, including hidden entries, with human-readable sizes.

### Understanding `ls -l` Output

Example:

`-rw-r--r-- 1 user user 2048 Dec 30 notes.txt`

| Field | Meaning |
|---|---|
| `-rw-r--r--` | File type and permissions |
| `1` | Link count |
| `user` | Owner |
| `user` | Group |
| `2048` | File size in bytes |
| `Dec 30` | Modification date |
| `notes.txt` | Filename |

The first character indicates the file type.

Common examples:

- `-` — Regular file.
- `d` — Directory.
- `l` — Symbolic link.

Detailed permission analysis belongs to the permissions lesson.

# 7. Hidden Files and Directories

Linux allows filenames to begin with a dot (`.`).

These are commonly called hidden files.

Examples:

- `.bashrc`
- `.profile`
- `.bash_history`
- `.config`

Hidden files are not normally displayed by a basic `ls` command.

To display them:

`ls -a`

To display them with detailed information:

`ls -la`

### 7.1 Why Are Files Hidden?

Hidden naming is commonly used to keep configuration files and other less frequently accessed entries out of ordinary directory listings.

Examples:

- Shell configuration.
- Application preferences.
- User-specific settings.
- Tool configuration.

**Important security point:** Hidden does not mean protected or encrypted. A hidden file can still be accessed if the user has the necessary permissions.

### 7.2 SOC Relevance

During an investigation, hidden files may be worth inspecting because:

- Scripts may be stored in hidden directories.
- Applications may store configuration there.
- Shell configuration files can reveal startup commands.
- Unexpected hidden files may deserve further examination.

However, hidden files are common in normal Linux systems and are not automatically malicious.

# 8. Changing Directories with `cd`

The `cd` command changes the current working directory.

Syntax:

`cd [directory]`

Examples:

| Command | Result |
|---|---|
| `cd /` | Moves to the root directory |
| `cd ~` | Moves to the user's home directory |
| `cd ..` | Moves to the parent directory |
| `cd /var/log` | Moves to `/var/log` |
| `cd Documents` | Moves into Documents if it exists in the current directory |
| `cd -` | Returns to the previous working directory |

### 8.1 Example Navigation

Suppose the current directory is:

`/home/user`

Command:

`cd /var/log`

The current directory becomes:

`/var/log`

Command:

`cd ..`

The current directory becomes:

`/var`

Command:

`cd ~`

The current directory becomes:

`/home/user`

### 8.2 Common Navigation Mistake

If a user enters:

`cd Documents`

but the directory does not exist in the current location, the shell displays an error.

The correct approach is to check the current location using `pwd` and inspect available directories using `ls`.

# 9. Reading Files from the Command Line

Linux provides several commands for viewing file contents.

## 9.1 `cat`

Purpose: Displays file contents in the terminal.

Syntax:

`cat filename`

Example:

`cat /etc/os-release`

This displays information about the installed Linux distribution.

Another example:

`cat /etc/passwd`

Displays account information stored in the system's local password database.

**SOC relevance:** Analysts may use `cat` to inspect configuration files and small log or text files.

Caution: Avoid using `cat` for very large files because it may produce excessive terminal output.

## 9.2 `less`

Purpose: Displays file contents one screen at a time.

Syntax:

`less filename`

Useful controls:

- Arrow keys — Move through the content.
- Space — Move forward one screen.
- `b` — Move backward one screen.
- `/word` — Search forward for a word.
- `n` — Move to the next search match.
- `q` — Exit.

Example:

`less /var/log/syslog`

This allows an analyst to examine a large log file without printing the entire file at once.

## 9.3 `head`

Purpose: Displays the beginning of a file.

Syntax:

`head filename`

By default, it displays the first 10 lines.

Example:

`head /etc/passwd`

To display a specific number of lines:

`head -n 5 /etc/passwd`

## 9.4 `tail`

Purpose: Displays the end of a file.

Syntax:

`tail filename`

By default, it displays the last 10 lines.

Example:

`tail /var/log/syslog`

To display the last 20 lines:

`tail -n 20 /var/log/syslog`

To follow a file as new lines are added:

`tail -f filename`

Example:

`tail -f /var/log/syslog`

This can be useful for observing new log events as they are written.

**SOC application:** Monitoring new log entries can help an analyst observe system activity during an investigation.

Note: The actual log file location depends on the Linux distribution and logging configuration.

# 10. Getting Help in Linux

Linux provides built-in documentation and help options.

Knowing how to access help is important because commands can have many options.

## 10.1 `man` — Manual Pages

Purpose: Opens the manual documentation for a command.

Syntax:

`man command`

Example:

`man ls`

This displays documentation for the `ls` command.

Useful controls:

- Arrow keys — Move through the manual.
- Space — Move forward.
- `/keyword` — Search.
- `q` — Exit.

## 10.2 `--help`

Many Linux commands support a `--help` option.

Example:

`ls --help`

This displays a summary of the command's usage and available options.

## 10.3 `help`

The `help` command provides documentation for shell built-in commands.

Example:

`help cd`

This is useful because `cd` is normally implemented as a shell built-in rather than a separate executable.

## 10.4 `type`

Purpose: Identifies how the shell interprets a command name.

Example:

`type cd`

It can identify whether a command is a shell built-in, alias, function or executable.

## 10.5 `which`

Purpose: Shows the executable path found through the shell's command search path.

Example:

`which python3`

This may display a path such as:

`/usr/bin/python3`

Note: `which` is not available on every minimal Linux installation. Shell alternatives include `type -a` and `command -v`.

## 10.6 `whereis`

Purpose: Searches standard locations for the binary, source and manual files associated with a command.

Example:

`whereis ls`

# 11. Command History

The Linux shell can maintain a history of previously entered commands.

## 11.1 `history`

Purpose: Displays previously executed shell commands recorded in the current shell's history.

Syntax:

`history`

Example:

`history`

Displays a numbered list of commands.

## 11.2 Searching Command History

Example:

`history | grep ssh`

This filters the displayed history for commands containing the word `ssh`.

The vertical bar (`|`) is called a pipe. It passes the output of one command to another command.

## 11.3 Repeating Previous Commands

The exclamation mark can be used for history expansion in shells such as Bash.

Examples:

- `!!` — Repeats the previous command.
- `!25` — Runs history entry number 25.
- `!ssh` — Runs the most recent command beginning with `ssh`.

Use history expansion carefully. Always understand the command before executing it again.

## 11.4 Security Importance of Command History

Command history may help an investigator understand administrative activity.

It may contain evidence of:

- Commands used to inspect the system.
- Files accessed by a user.
- Scripts executed.
- Administrative troubleshooting.
- Potentially suspicious activity.

However, command history is not a complete or authoritative audit record.

Limitations include:

- Commands may not have been saved.
- History can be modified or deleted.
- Different shells maintain different history formats.
- Multiple sessions may have separate histories.
- Sensitive information may accidentally be recorded.

A SOC Analyst should correlate history with authentication logs, process information, audit records and other evidence.

# 12. Linux Command-Line Concepts

## 12.1 Standard Input (stdin)

Standard input is the data a command receives.

By default, it commonly comes from the keyboard.

## 12.2 Standard Output (stdout)

Standard output is the normal output produced by a command.

By default, it is commonly displayed in the terminal.

## 12.3 Standard Error (stderr)

Standard error is used for error messages and diagnostic output.

It is separate from standard output.

## 12.4 Pipe (`|`)

A pipe sends the standard output of one command to the standard input of another command.

Example:

`history | grep ssh`

The history command produces output, and grep searches that output for the requested text.

## 12.5 Redirection

Redirection changes where command input or output goes.

Common operators:

| Operator | Purpose |
|---|---|
| `>` | Redirects standard output and overwrites the destination |
| `>>` | Appends standard output |
| `<` | Takes standard input from a file |
| `2>` | Redirects standard error |

Examples:

`ls > files.txt`

Saves standard output to a file, replacing its previous contents.

`history >> command-history.txt`

Appends command history to a file.

`command 2> errors.txt`

Redirects standard error to a file.

**Security caution:** Be careful with `>` because it can overwrite important files.

# 13. Common Linux Errors and Troubleshooting

## 13.1 Command Not Found

Example:

`unknowncommand`

Possible reason:

- The command does not exist.
- The required program is not installed.
- The command is not available through the current PATH.

Useful checks:

- `type command`
- `command -v command`
- Check the command spelling.

## 13.2 No Such File or Directory

Example:

`cd /wrong/path`

Possible reasons:

- Incorrect path.
- Incorrect capitalization.
- Directory does not exist.
- Typographical error.

Useful checks:

- `pwd`
- `ls`
- Verify the path.

## 13.3 Permission Denied

This means the current user does not have sufficient permission to perform the requested operation.

Possible reasons:

- Insufficient file permissions.
- Restricted directory access.
- Administrative access is required.

Do not automatically try to bypass permissions. First understand why access is restricted.

## 13.4 Is a Directory

A command may expect a file but receive a directory instead.

The correct approach is to inspect the target and use a command appropriate for directories.

# 14. SOC Analyst Applications

Linux command-line knowledge is essential for system reconnaissance and investigation.

| SOC Task | Relevant Commands | Purpose |
|---|---|---|
| Identify current user | `whoami` | Determine the active username |
| Check current location | `pwd` | Confirm working directory |
| Inspect directory contents | `ls -lah` | Identify visible and hidden entries |
| Navigate to logs | `cd /var/log` | Access common log directory |
| Inspect configuration | `cat`, `less` | Read configuration files |
| Review recent file content | `tail` | Examine the latest log entries |
| Monitor live log activity | `tail -f` | Observe new log entries |
| Find command documentation | `man`, `--help` | Understand command behaviour |
| Review previous commands | `history` | Examine recorded shell commands |

## 14.1 Example SOC Investigation Scenario

Imagine a SOC Analyst is investigating suspicious activity on a Linux server.

The analyst may need to:

1. Identify the current user.
2. Confirm the current working directory.
3. Navigate to the log directory.
4. Inspect available log files.
5. Read relevant log contents.
6. Review recent log entries.
7. Check command history where available.
8. Correlate findings with other security evidence.

This is an initial investigation workflow, not proof of malicious activity by itself.

# 15. Important Command Reference

| Command | Purpose |
|---|---|
| `pwd` | Display current working directory |
| `ls` | List directory contents |
| `ls -l` | Display detailed file information |
| `ls -a` | Show hidden entries |
| `ls -lah` | Detailed listing with hidden entries and readable sizes |
| `cd` | Change directory |
| `cd ..` | Move to parent directory |
| `cd ~` | Move to home directory |
| `cd /` | Move to root directory |
| `cd -` | Return to previous directory |
| `cat` | Display file contents |
| `less` | View file contents page by page |
| `head` | Display beginning of a file |
| `tail` | Display end of a file |
| `tail -f` | Follow new file entries |
| `man` | Open command manual |
| `history` | Display recorded command history |
| `clear` | Clear terminal display |
| `whoami` | Display current username |
| `type` | Identify command type |
| `which` | Locate an executable through PATH |
| `whereis` | Locate binary, source and manual files |
| `grep` | Search text for matching patterns |

# 16. Day 02 Key Takeaways

1. The command line allows users to interact with Linux using text commands.
2. The terminal provides the interface, while the shell interprets commands.
3. A command can contain a name, options and arguments.
4. Linux uses a hierarchical filesystem beginning at `/`.
5. Absolute paths begin at the root directory.
6. Relative paths depend on the current working directory.
7. `pwd` identifies the current directory.
8. `ls` lists directory contents.
9. `cd` changes the current directory.
10. Hidden files commonly begin with a dot.
11. `cat`, `less`, `head` and `tail` are used to read files.
12. `man` and `--help` provide command documentation.
13. `history` displays previously recorded commands.
14. Pipes and redirection help connect commands and manage output.
15. Linux navigation and file inspection are important skills for SOC investigations.

# 17. Revision Checklist

- [ ] Explain the command line.
- [ ] Differentiate between terminal, shell and kernel.
- [ ] Understand command names, options and arguments.
- [ ] Explain the Linux filesystem hierarchy.
- [ ] Identify important directories such as `/etc`, `/var`, `/home` and `/tmp`.
- [ ] Differentiate between absolute and relative paths.
- [ ] Understand `/`, `~`, `.` and `..`.
- [ ] Explain `pwd`, `ls` and `cd`.
- [ ] Understand hidden files and `ls -a`.
- [ ] Explain how to read files using `cat`, `less`, `head` and `tail`.
- [ ] Understand `man`, `--help` and `type`.
- [ ] Explain command history.
- [ ] Understand standard input, output and error.
- [ ] Explain pipes and redirection.
- [ ] Identify common command-line errors.
- [ ] Describe how Linux commands support SOC investigations.

# 18. Lesson Completion Summary

**Lesson:** Day 02 — Essential Linux Commands and Navigation

**Main focus:** Linux command-line fundamentals, filesystem hierarchy, navigation, directory listings, hidden files, file viewing, help documentation and command history.

**Learning outcome:** Developed the foundational knowledge required to navigate Linux systems and locate information during security investigations.

**Practical status:** This document explains command behaviour and examples. It does not claim that every example was executed during the lesson.

---

**SOC Analyst Journey | Week 03 | Day 02**
