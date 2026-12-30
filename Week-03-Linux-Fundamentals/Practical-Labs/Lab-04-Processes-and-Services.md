# Lab 04 — Linux Processes and Services

## 1. Lab Overview

| Field | Details |
|---|---|
| Lab Number | 04 |
| Lab Title | Linux Processes and Services |
| Operating System | Kali Linux |
| Category | Linux System Monitoring / SOC Investigation |
| Difficulty | Beginner |
| Focus | Process identification, process trees, and service investigation |

## 2. Objective

The objective of this lab was to understand how Linux manages running processes and background services.

Processes and services are important investigation areas because malicious programs may execute in the background, consume system resources, or establish persistence.

The lab focused on:

- Identifying running processes.
- Monitoring processes and resource usage.
- Understanding parent-child process relationships.
- Searching for specific processes.
- Inspecting process details.
- Investigating systemd services.
- Identifying running and enabled services.
- Checking for failed services.

## 3. Tools and Commands Used

| Command | Purpose |
|---|---|
| `ps aux` | Displays running processes |
| `top` | Monitors processes and system resources |
| `pstree -p` | Displays processes in a tree structure with PIDs |
| `pgrep -a bash` | Searches for Bash processes and displays their command lines |
| `ps -fp PID` | Displays details about a specific process |
| `systemctl status ssh` | Displays SSH service status |
| `systemctl --failed` | Lists failed system units |
| `systemctl list-units --type=service --state=running` | Lists currently running services |
| `systemctl list-unit-files --type=service` | Lists installed service unit files and their enablement states |

## 4. Practical Procedure

### Task 1 — Identify Running Processes

Commands executed:

```bash
ps aux
top
```

**Purpose:**

- `ps aux` displays a snapshot of running processes.
- `top` provides a continuously updating view of processes and resource usage.

Important process information includes:

- User running the process.
- Process ID (PID).
- CPU usage.
- Memory usage.
- Process state.
- Command being executed.

**Security Relevance:**

SOC Analysts inspect running processes to identify unfamiliar programs, suspicious command execution, and unusual resource consumption.

### Task 2 — Investigate the Process Tree

Command executed:

```bash
pstree -p
```

**Purpose:**

This command displays processes in a hierarchical tree structure and includes their process IDs.

It helps show parent-child process relationships.

**Security Relevance:**

Process relationships can reveal suspicious execution chains.

For example, an unexpected process launched by a web server or another normally restricted service may require investigation.

### Task 3 — Identify Specific Processes

Commands executed:

```bash
pgrep -a bash
```

After identifying a process ID, inspect its details:

```bash
ps -fp PID
```

Replace `PID` with the actual process ID returned by the search.

**Purpose:**

- `pgrep` searches for processes by name or pattern.
- `-a` displays the full command line.
- `ps -fp` displays detailed information about a selected process.

**Security Relevance:**

Searching for specific processes helps analysts investigate suspicious programs and understand which commands are executing.

### Task 4 — Investigate SSH Service Status

Command executed:

```bash
systemctl status ssh
```

**Purpose:**

This command displays information about the SSH service, including its current state and recent service messages.

**Security Relevance:**

SSH provides remote access to Linux systems. Analysts should understand whether the service is active and whether its activity is expected.

An unexpected SSH service state or configuration change may require investigation.

### Task 5 — Identify Failed Services

Command executed:

```bash
systemctl --failed
```

**Purpose:**

Displays system units that are currently in a failed state.

**Security Relevance:**

Unexpected service failures may indicate system problems, configuration errors, or possible interference with security-related services.

A failed service alone does not prove malicious activity.

### Task 6 — Investigate Running Services

Commands executed:

```bash
systemctl list-units --type=service --state=running
systemctl list-unit-files --type=service
```

**Purpose:**

- The first command lists currently running service units.
- The second command lists installed service unit files and their enablement states.

**Important Difference:**

- Running means the service is currently active.
- Enabled means the service is configured to start automatically through its applicable systemd enablement configuration.

A service can be enabled but not currently running, or running without being enabled for automatic startup.

**Security Relevance:**

Reviewing services helps analysts identify unexpected background services and investigate possible persistence mechanisms.

## 5. Observations and Findings

During this lab, the following activities were performed:

| Investigation Area | Observation |
|---|---|
| Running Processes | Process information was collected using `ps aux` |
| Resource Monitoring | Processes and resource usage were monitored using `top` |
| Process Relationships | Process hierarchy was inspected using `pstree -p` |
| Process Identification | Bash processes were searched using `pgrep -a bash` |
| Process Details | Individual process information was examined using `ps -fp` |
| SSH Service | SSH service status was inspected |
| Failed Services | Failed system units were checked |
| Running Services | Active service units were listed |
| Service Configuration | Installed service unit files and enablement states were examined |

### Important Learning

Linux processes and services are different concepts:

- A process is an executing instance of a program.
- A service is a background system function or application, commonly managed by a service manager such as systemd.

Services usually run through one or more processes.

## 6. SOC Analyst Perspective

Process and service investigation is important when identifying suspicious system activity.

A SOC Analyst may investigate:

- Unknown running processes.
- Processes using unusual amounts of CPU or memory.
- Suspicious parent-child process relationships.
- Unexpected command-line arguments.
- Unfamiliar background services.
- Unexpected service startup behavior.
- Security services that have stopped or failed.

### Real-World Application

If an endpoint monitoring system reports an unfamiliar process, an analyst may first inspect:

```bash
ps aux
```

Then examine process relationships:

```bash
pstree -p
```

They can search for a process by name:

```bash
pgrep -a process_name
```

After obtaining the PID, they can inspect it:

```bash
ps -fp PID
```

If the activity is related to a system service, they can investigate its status:

```bash
systemctl status service_name
```

These steps help build an initial understanding of the suspicious activity.

**Important:** A process name alone is not enough to determine whether a program is malicious. Its executable path, command line, parent process, user, network activity, and associated logs should also be considered.

## 7. Key Learning Outcomes

After completing this lab, I learned:

- How to list running Linux processes.
- How to monitor CPU and memory usage.
- How to understand process relationships.
- How to search for specific processes.
- How to inspect process details using a PID.
- How to check SSH service status.
- How to identify failed services.
- How to list running systemd services.
- How to inspect service enablement states.
- Why process and service monitoring matters in SOC investigations.

## 8. Conclusion

This lab introduced Linux process monitoring and service investigation.

I practiced identifying processes, inspecting process relationships, searching for specific commands, and examining systemd services.

These skills provide a foundation for identifying suspicious programs, unexpected background activity, and possible persistence mechanisms during security investigations.

**Lab 04 Status:** Process and service investigation exercises completed and documented.

## 9. Evidence

Screenshots for this lab are stored in the Week 03 Screenshots directory.

| Screenshot | Description |
|---|---|
| `14-running-processes-investigation.png` | Running process and resource monitoring |
| `15-process-tree-investigation.png` | Process hierarchy |
| `16-process-identification-and-details.png` | Process search and detailed inspection |
| `17-systemd-service-investigation.png` | SSH service status and failed services |
| `18-running-and-enabled-services.png` | Running services and service unit configuration |
