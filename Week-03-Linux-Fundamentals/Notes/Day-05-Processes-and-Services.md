# Day 05 — Linux Processes and Services
## Week 03: Linux for SOC Analysts

---

# 1. Learning Objectives

The purpose of this lesson is to understand how Linux manages running programs, processes and background services.

By the end of this lesson, I should be able to:

- Understand Linux processes.
- Differentiate between programs and processes.
- Understand Process IDs (PID) and Parent Process IDs (PPID).
- Understand foreground and background processes.
- Identify running processes.
- Monitor system resource usage.
- Understand process states.
- Understand signals and process termination.
- Understand Linux services and daemons.
- Understand systemd and service management.
- Start, stop, restart and inspect services.
- Investigate suspicious processes and services.
- Apply process and service knowledge to SOC investigations.

# 2. Understanding Linux Processes

A process is a running instance of a program.

When a program is executed, the operating system creates a process to manage its execution.

A process requires resources such as:

- CPU time.
- Memory.
- Files and file descriptors.
- Network connections, when needed.
- Access to system resources.

Examples of processes include:

- Web browsers.
- Terminal shells.
- SSH services.
- Database applications.
- Background monitoring tools.
- System logging services.

## 2.1 Program vs Process

| Program | Process |
|---|---|
| A stored set of instructions | A running instance of a program |
| Exists as a file or executable | Exists while the program is executing |
| Does not necessarily consume CPU while inactive | Uses system resources while running |
| Can be executed multiple times | Each execution can create a separate process |

Example:

A browser installed on Linux is a program. When the browser is opened, the operating system creates one or more processes.

## 2.2 Why Processes Matter in SOC

SOC Analysts monitor processes to identify:

- Unknown programs.
- Suspicious command execution.
- Unexpected resource usage.
- Unauthorized scripts.
- Malware activity.
- Unusual parent-child process relationships.
- Processes making unexpected network connections.

A suspicious process should be investigated using multiple sources of evidence.

# 3. Understanding Process IDs

Linux assigns identifiers to processes.

These identifiers help administrators and analysts identify and manage running processes.

## 3.1 PID — Process ID

PID stands for Process ID.

It is a numeric identifier assigned to a process.

Example:

`PID 1250`

This identifies a particular process while that process exists.

## 3.2 PPID — Parent Process ID

PPID stands for Parent Process ID.

It identifies the parent process that created or started another process.

Example:

A terminal shell starts a command.

- Shell: Parent process.
- Command: Child process.

The child's PPID normally identifies the shell that started it.

## 3.3 Understanding Parent and Child Processes

Processes can create other processes.

This creates a parent-child relationship.

Example:

```text
systemd
   |
   ├── sshd
   |
   ├── cron
   |
   └── systemd-logind
```

This is a simplified illustration. Actual process relationships depend on the distribution and system configuration.

SOC importance:

Investigating parent-child relationships can help identify unusual execution chains.

For example, an unexpected shell started by a service may deserve further investigation.

# 4. Identifying Running Processes

Linux provides several commands to inspect running processes.

## 4.1 `ps` — Process Status

Purpose: Displays information about processes.

Basic command:

`ps`

Displays processes associated with the current terminal session.

## 4.2 `ps aux`

Purpose: Displays a detailed snapshot of processes across the system.

Command:

`ps aux`

Important columns:

| Column | Meaning |
|---|---|
| USER | Process owner |
| PID | Process ID |
| %CPU | CPU usage percentage |
| %MEM | Memory usage percentage |
| VSZ | Virtual memory size |
| RSS | Resident memory size |
| TTY | Associated terminal |
| STAT | Process state |
| START | Process start information |
| TIME | Accumulated CPU time |
| COMMAND | Command used to start the process |

SOC importance:

An analyst can use `ps aux` to identify unknown processes, unusual command arguments and unexpected process ownership.

## 4.3 `ps -ef`

Purpose: Displays processes in a full-format listing.

Command:

`ps -ef`

Important columns:

- UID.
- PID.
- PPID.
- C.
- STIME.
- TTY.
- TIME.
- CMD.

This format is especially useful for examining parent-child process relationships.

## 4.4 `ps -p`

Purpose: Displays information about a particular PID.

Example:

`ps -p 1250 -f`

This displays detailed information about process ID 1250.

Replace `1250` with an actual PID from your system.

## 4.5 `pgrep`

Purpose: Searches for processes by name or other matching criteria.

Example:

`pgrep ssh`

Displays PIDs of processes matching `ssh`.

To display process names and PIDs:

`pgrep -a ssh`

This can help identify which command is associated with a matching process.

Important:

Process-name matching is not proof of legitimacy. Investigate the executable path, command arguments and process context.

# 5. Monitoring Processes in Real Time

## 5.1 `top`

Purpose: Provides a continuously updating view of system processes and resource usage.

Command:

`top`

Information includes:

- System uptime.
- Number of users.
- Load averages.
- CPU usage.
- Memory usage.
- Running processes.
- Process IDs.
- Process owners.
- Resource consumption.

Common interactive keys:

| Key | Purpose |
|---|---|
| `q` | Quit |
| `P` | Sort by CPU usage |
| `M` | Sort by memory usage |
| `k` | Send a signal to a process |
| `h` | Display help |

SOC importance:

An analyst can use `top` to identify processes consuming unusually high CPU or memory resources.

High resource usage is not automatically malicious. It may be caused by legitimate system activity.

## 5.2 `htop`

Purpose: Provides an interactive process-monitoring interface.

Command:

`htop`

Features commonly include:

- Process listing.
- CPU usage.
- Memory usage.
- Process filtering.
- Process-tree view.
- Interactive process management.

It may not be installed by default.

On Debian-based systems, an administrator can install it using:

`sudo apt install htop`

Only install software when authorized and required.

# 6. Understanding Process States

Linux processes can exist in different states.

The `STAT` column in `ps` provides information about a process's state.

| State | Symbol | Meaning |
|---|---|---|
| Running | R | Running or ready to run |
| Interruptible sleep | S | Waiting for an event and can normally be interrupted |
| Uninterruptible sleep | D | Waiting in an uninterruptible kernel wait, commonly I/O |
| Stopped | T | Stopped by a job-control or signal mechanism |
| Zombie | Z | Process has exited but its parent has not yet collected its exit status |
| Idle | I | Idle kernel thread |

Additional state modifiers may appear in the `STAT` column.

## 6.1 Running State

A process is currently executing or waiting for CPU time.

## 6.2 Sleeping State

A process is waiting for an event or resource.

Sleeping processes are normal and common in Linux.

## 6.3 Stopped State

A process has been suspended.

It may be resumed later.

## 6.4 Zombie State

A zombie process has finished executing but still has an entry in the process table because its parent has not collected its exit status.

A zombie process does not continue executing normally.

A small number of short-lived zombies may occur during normal operation.

Persistent or numerous zombie processes may indicate an application or process-management problem.

## 6.5 Uninterruptible Sleep

A process in `D` state is commonly waiting for kernel-level I/O or another uninterruptible operation.

It generally cannot respond immediately to ordinary termination signals while in that state.

SOC importance:

Process-state information helps distinguish normal waiting activity from abnormal process behaviour.

# 7. Understanding Foreground and Background Processes

Linux supports running processes in the foreground or background of a shell.

## 7.1 Foreground Process

A foreground process runs attached to the current terminal session.

The shell normally waits for the foreground command to finish before accepting another command.

Example:

`ping 127.0.0.1`

This runs in the foreground until stopped or completed.

Press:

`Ctrl + C`

to send an interrupt signal to the foreground process.

## 7.2 Background Process

A background process runs without keeping the shell occupied in the same way as a foreground job.

Add `&` to the end of a command.

Example:

`ping 127.0.0.1 &`

The shell starts the command as a background job and normally returns a job identifier and PID.

## 7.3 `jobs`

Purpose: Displays background and suspended jobs associated with the current shell.

Command:

`jobs`

Example:

`[1]+ Running ping 127.0.0.1 &`

The output depends on the jobs currently managed by the shell.

## 7.4 `bg`

Purpose: Resumes a suspended job in the background.

Example:

`bg %1`

Resumes job number 1 in the background.

## 7.5 `fg`

Purpose: Brings a background or suspended job into the foreground.

Example:

`fg %1`

Brings job number 1 into the foreground.

Important:

Shell jobs are not the same as systemd services. A job managed by one terminal shell may be affected when that shell exits.

# 8. Managing Processes

Linux provides commands to send signals to processes.

Signals allow processes to receive requests such as termination or interruption.

## 8.1 `kill`

Purpose: Sends a signal to a process.

Syntax:

`kill PID`

By default, `kill PID` sends SIGTERM.

Example:

`kill 1250`

Requests graceful termination of process 1250.

## 8.2 Important Process Signals

| Signal | Number | Purpose |
|---|---:|---|
| SIGHUP | 1 | Hangup; applications may use it to reload configuration |
| SIGINT | 2 | Interrupt |
| SIGKILL | 9 | Forcefully terminate a process |
| SIGTERM | 15 | Request graceful termination |
| SIGSTOP | 19 on common Linux architectures | Stop a process |

Signal numbers can be architecture-dependent, so signal names are generally clearer.

## 8.3 Graceful Termination

Example:

`kill -TERM 1250`

Requests the process to terminate.

The process can handle or ignore SIGTERM.

## 8.4 Forceful Termination

Example:

`kill -9 1250`

Sends SIGKILL.

The process cannot catch or ignore SIGKILL.

This should be a last resort because it does not allow the process to perform normal cleanup.

## 8.5 `pkill`

Purpose: Sends a signal to processes matching a name or pattern.

Example:

`pkill -TERM firefox`

Requests termination of matching Firefox processes.

Use precise matching and verify the target before sending signals.

## 8.6 `killall`

Purpose: Sends a signal to processes matching a process name.

Example:

`killall -TERM firefox`

Terminates matching processes by name through SIGTERM by default.

Availability and behaviour may vary across systems.

**Security warning:** Never terminate unknown system processes blindly. Doing so can interrupt services, destroy volatile evidence or affect system availability.

# 9. Understanding Linux Services

A service is a background component that provides functionality to the operating system or other applications.

Services commonly run without requiring an interactive user terminal.

Examples:

- SSH service.
- Cron service.
- Web server.
- Database server.
- Network management service.
- Logging service.

## 9.1 What Is a Daemon?

A daemon is a background process that provides a service or performs a system task.

Daemon names often end in the letter `d`.

Examples:

- `sshd`
- `cron`
- `systemd`

However, not every background process is a daemon.

## 9.2 Process vs Service

| Process | Service |
|---|---|
| A running instance of a program | A managed system or application function |
| Has a PID | May manage one or multiple processes |
| Can be started by many mechanisms | Often managed by a service manager |
| Can be temporary | Often intended to run continuously or on demand |

A service may create several processes, and one process does not necessarily represent an entire service.

# 10. Understanding systemd

`systemd` is a widely used Linux system and service manager.

It is responsible for tasks such as:

- Starting system services.
- Managing service dependencies.
- Tracking service states.
- Starting services during boot.
- Managing system targets.
- Coordinating system startup.

On many Linux distributions, systemd is the first userspace process and normally has PID 1.

Verify PID 1 using:

`ps -p 1 -f`

On a system using systemd, this commonly identifies the systemd process.

## 10.1 systemd Units

systemd manages different types of units.

Examples include:

| Unit Type | Purpose |
|---|---|
| `.service` | System or application service |
| `.target` | Groups units into a system state |
| `.socket` | Socket-based activation |
| `.timer` | Scheduled activation |
| `.mount` | Filesystem mount |
| `.path` | Path-based activation |

SOC importance:

Unexpected or modified service units, timers and socket units may provide persistence or unauthorized execution mechanisms.

# 11. Inspecting Services with systemctl

`systemctl` is the command-line tool used to interact with systemd.

## 11.1 Check Service Status

Syntax:

`systemctl status service-name`

Example:

`systemctl status ssh`

Displays information such as:

- Service name.
- Loaded unit file.
- Whether it is enabled.
- Current active state.
- Main PID, where applicable.
- Recent service log messages.

## 11.2 Check Whether a Service Is Running

Command:

`systemctl is-active ssh`

Possible results include:

- `active`
- `inactive`
- `failed`
- Other states depending on the service.

## 11.3 Check Whether a Service Starts at Boot

Command:

`systemctl is-enabled ssh`

Common results include:

- `enabled`
- `disabled`
- `static`
- `masked`

Important distinction:

- Active means the service is currently running or active.
- Enabled means it is configured to start automatically through its enablement configuration.
- A service can be active but disabled.
- A service can be enabled but currently inactive.

## 11.4 Start a Service

Syntax:

`sudo systemctl start service-name`

Example:

`sudo systemctl start ssh`

Starts the SSH service.

## 11.5 Stop a Service

Syntax:

`sudo systemctl stop service-name`

Example:

`sudo systemctl stop ssh`

Stops the SSH service.

## 11.6 Restart a Service

Syntax:

`sudo systemctl restart service-name`

Example:

`sudo systemctl restart ssh`

Stops and starts the service again.

This may interrupt active connections or application availability.

## 11.7 Reload a Service

Syntax:

`sudo systemctl reload service-name`

Requests that a service reload its configuration without a full restart, if the service supports it.

Not every service supports reload.

## 11.8 Enable a Service

Syntax:

`sudo systemctl enable service-name`

Configures the service to start automatically according to its unit configuration.

## 11.9 Disable a Service

Syntax:

`sudo systemctl disable service-name`

Removes its automatic startup enablement.

This does not necessarily stop a currently running service.

## 11.10 Mask a Service

Command:

`sudo systemctl mask service-name`

Prevents the service from being started through normal systemd activation while it remains masked.

Unmask using:

`sudo systemctl unmask service-name`

Masking is a stronger restriction than disabling.

Only change service states when authorized.

# 12. Listing Running and Failed Services

## 12.1 List Running Services

Command:

`systemctl list-units --type=service --state=running`

Displays services currently in the running state.

## 12.2 List All Loaded Services

Command:

`systemctl list-units --type=service`

Displays loaded service units.

## 12.3 List Failed Units

Command:

`systemctl --failed`

Displays units that systemd considers failed.

SOC importance:

Failed services may indicate configuration problems, application failures or attempted interference. They require investigation rather than automatic classification as malicious.

## 12.4 List Installed Service Unit Files

Command:

`systemctl list-unit-files --type=service`

Displays installed service unit files and their enablement states.

This can help identify unfamiliar service configurations.

# 13. Inspecting Process Trees

A process tree shows parent-child relationships between processes.

## 13.1 `pstree`

Purpose: Displays processes in a tree structure.

Command:

`pstree`

Displays a process hierarchy.

To include PIDs:

`pstree -p`

This helps analysts understand which process started another process.

## 13.2 Why Process Trees Matter

Consider this simplified example:

```text
systemd
   |
   └── sshd
         |
         └── shell
               |
               └── command
```

This illustrates how a remote login service may lead to a user shell and commands.

Actual process trees vary according to the operating system and application.

SOC analysts use process trees to identify:

- Unusual parent processes.
- Unexpected shell creation.
- Suspicious execution chains.
- Processes started by unfamiliar services.

# 14. Monitoring CPU and Memory Usage

Processes consume system resources.

Monitoring resource usage can help identify abnormal activity.

## 14.1 CPU Usage

CPU usage represents how much processing time a process consumes.

High CPU usage may be caused by:

- Heavy legitimate workloads.
- Software compilation.
- System updates.
- Resource-intensive applications.
- Malicious or unwanted processes.

## 14.2 Memory Usage

Memory usage represents the amount of system memory used by a process.

Unexpected memory consumption can be a sign of:

- Memory leaks.
- Application errors.
- Excessive workloads.
- Suspicious activity.

## 14.3 Useful Commands

`top`

Provides continuously updating process and resource information.

`ps aux`

Provides a process snapshot.

`free -h`

Displays memory usage in human-readable units.

`uptime`

Displays system uptime and load averages.

Important:

Linux load average is not the same as CPU utilization. It represents the average number of tasks that are runnable or in uninterruptible sleep over different time periods.

# 15. Service and Process Logs

Logs provide evidence about service activity and failures.

systemd commonly works with the journal, which can be queried using `journalctl`.

## 15.1 View Recent System Logs

Command:

`journalctl -n 50 --no-pager`

Displays the most recent 50 journal entries.

## 15.2 View Logs for a Specific Service

Command:

`journalctl -u ssh --no-pager`

Displays journal entries associated with the SSH unit.

## 15.3 View Recent Service Logs

Command:

`journalctl -u ssh -n 50 --no-pager`

Displays recent SSH service entries.

## 15.4 View Errors

Command:

`journalctl -p err -n 20 --no-pager`

Displays recent journal entries at error priority and higher severity.

## 15.5 Follow Logs in Real Time

Command:

`journalctl -f`

Continuously displays new journal entries.

Press `Ctrl + C` to stop following the log.

SOC importance:

Combining process information, service status and logs helps analysts understand what happened and when.

# 16. Common Process and Service Security Risks

## 16.1 Suspicious Processes

Unknown or unexpected processes may indicate unauthorized software or malicious activity.

Investigate:

- Process name.
- PID and PPID.
- Executable location.
- Command-line arguments.
- User account.
- Resource usage.
- Network connections.
- Related logs.

## 16.2 Unexpected Services

An unfamiliar service may be legitimate software or an unauthorized addition.

Investigate:

- Service description.
- Unit file location.
- Executable path.
- Service account.
- Startup configuration.
- Creation or modification time.
- Related logs.

## 16.3 Persistence Through Services

An attacker may attempt to maintain access by creating or modifying a service that starts automatically.

Potential indicators include:

- Unexpected enabled services.
- Unfamiliar unit files.
- Unusual service executables.
- Suspicious startup dependencies.
- Unexplained service modifications.

## 16.4 Resource Abuse

A process that consumes unusually high CPU or memory may affect system availability.

The analyst should identify the process and determine whether the activity is expected.

## 16.5 Process Termination

An attacker or malfunctioning application may terminate security-related processes.

Unexpected service stops or repeated failures may require investigation.

# 17. Useful Commands for SOC Analysts

| Command | Purpose |
|---|---|
| `ps` | Display processes associated with the terminal |
| `ps aux` | Display processes across the system |
| `ps -ef` | Full-format process listing |
| `ps -p PID -f` | Inspect a particular process |
| `pgrep -a name` | Find processes by name |
| `top` | Monitor processes and resources |
| `htop` | Interactive process monitoring |
| `pstree -p` | Display process hierarchy |
| `jobs` | Display shell-managed jobs |
| `bg` | Resume a suspended job in the background |
| `fg` | Bring a job into the foreground |
| `kill PID` | Request process termination using SIGTERM by default |
| `pkill name` | Send a signal to matching processes |
| `systemctl status service` | Inspect service status |
| `systemctl is-active service` | Check active state |
| `systemctl is-enabled service` | Check boot enablement |
| `systemctl --failed` | List failed units |
| `systemctl list-units --type=service` | List loaded service units |
| `journalctl -u service` | View logs for a service |
| `free -h` | Display memory usage |
| `uptime` | Display uptime and load averages |

# 18. Example SOC Investigation Scenario

## Scenario: An Unknown Process Is Consuming High CPU

A SOC Analyst receives an alert that an unfamiliar process is consuming unusually high CPU resources.

The analyst should investigate the process before taking action.

### Step 1 — Review Running Processes

`ps aux`

Identify processes with unusual resource consumption.

### Step 2 — Monitor in Real Time

`top`

Observe CPU and memory usage.

### Step 3 — Identify the Process

`ps -p PID -f`

Replace `PID` with the actual process ID.

Review:

- Process owner.
- PID.
- PPID.
- Command.

### Step 4 — Inspect the Process Tree

`pstree -p`

Understand which process started the suspicious process.

### Step 5 — Check Related Services

If the process appears to be service-related:

`systemctl status service-name`

Inspect the service's state and configuration.

### Step 6 — Review Logs

`journalctl -u service-name -n 50 --no-pager`

Look for relevant service events and errors.

### Step 7 — Correlate Evidence

Review:

- Process information.
- Parent-child relationships.
- Service configuration.
- CPU and memory usage.
- Network activity.
- Authentication events.
- System logs.

### Step 8 — Document Findings

Record:

- Process name.
- PID and PPID.
- Owner.
- Resource usage.
- Executable path.
- Associated service.
- Relevant timestamps.
- Evidence and conclusion.

**Important:** High CPU usage or an unfamiliar process name alone does not prove malicious activity. Preserve evidence and follow the incident-response procedure before terminating a process.

# 19. Important Revision Points

1. A process is a running instance of a program.
2. PID identifies a process.
3. PPID identifies its parent process.
4. `ps aux` displays processes across the system.
5. `ps -ef` provides a full-format process listing.
6. `pgrep` searches for processes by name or pattern.
7. `top` monitors processes and system resources.
8. `htop` provides interactive process monitoring.
9. `pstree` displays process relationships.
10. Processes can run in the foreground or background.
11. `jobs` displays jobs managed by the current shell.
12. `bg` resumes a suspended job in the background.
13. `fg` brings a job into the foreground.
14. `kill` sends a signal to a process.
15. SIGTERM requests graceful termination.
16. SIGKILL forcefully terminates a process.
17. A service provides background functionality.
18. A daemon is a background process.
19. systemd is a widely used system and service manager.
20. `systemctl` manages systemd units.
21. Active and enabled are different service states.
22. `systemctl --failed` lists failed units.
23. `journalctl` retrieves systemd journal entries.
24. Process trees help identify suspicious execution relationships.
25. Unexpected services may indicate persistence or unauthorized configuration changes.

# 20. Revision Checklist

- [ ] Explain a Linux process.
- [ ] Differentiate between a program and process.
- [ ] Explain PID and PPID.
- [ ] Understand `ps aux` and `ps -ef`.
- [ ] Understand `pgrep`.
- [ ] Explain `top` and `htop`.
- [ ] Identify common process states.
- [ ] Explain foreground and background processes.
- [ ] Understand `jobs`, `bg` and `fg`.
- [ ] Explain process signals.
- [ ] Differentiate SIGTERM and SIGKILL.
- [ ] Explain services and daemons.
- [ ] Understand systemd.
- [ ] Understand systemd unit types.
- [ ] Use `systemctl` to inspect services.
- [ ] Differentiate active and enabled services.
- [ ] Identify failed services.
- [ ] Understand process trees.
- [ ] Use `journalctl` to investigate service activity.
- [ ] Identify suspicious processes and services.
- [ ] Explain service-based persistence.
- [ ] Describe a basic SOC process investigation.

# 21. Lesson Completion Summary

**Lesson:** Day 05 — Linux Processes and Services

**Main focus:** Process management, process identification, process states, resource monitoring, signals, Linux services, systemd and service logs.

**Learning outcome:** Developed the foundational knowledge required to monitor Linux processes, investigate services and identify potentially suspicious execution or persistence activity.

**Practical status:** This document explains commands and concepts. It does not claim that every example or investigation command was executed during the lesson.

---

**SOC Analyst Journey | Week 03 | Day 05**
