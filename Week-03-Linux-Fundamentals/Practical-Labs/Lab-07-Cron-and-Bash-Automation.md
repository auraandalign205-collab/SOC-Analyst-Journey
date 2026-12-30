# Lab 07 — Cron, Bash Scripting and SOC Automation

## 1. Lab Overview

| Field | Details |
|---|---|
| Lab Number | 07 |
| Lab Title | Cron, Bash Scripting and SOC Automation |
| Operating System | Kali Linux |
| Category | Linux Automation / Security Monitoring |
| Difficulty | Beginner |
| Focus | Scheduled tasks, Bash scripting, and automated system monitoring |

## 2. Objective

The objective of this lab was to understand how Linux schedules automated tasks using Cron and how Bash scripts can simplify repetitive system-monitoring activities.

Automation is important in Security Operations Center (SOC) environments because analysts often need to collect system information, monitor security-related activity, and perform repetitive checks efficiently.

The lab focused on:

- Inspecting user and system-wide Cron jobs.
- Understanding scheduled task configuration.
- Exploring Cron directories.
- Creating and executing a Bash script.
- Collecting basic system and network information.
- Generating a simple SOC monitoring report.

## 3. Tools and Commands Used

| Command | Purpose |
|---|---|
| `crontab -l` | Displays the current user's scheduled Cron jobs |
| `sudo crontab -l` | Displays root user's scheduled Cron jobs |
| `cat /etc/crontab` | Displays the system-wide Cron configuration |
| `ls -lah /etc/cron.d/` | Lists additional system-wide Cron configuration files |
| `ls -lah /etc/cron.daily/` | Lists daily scheduled task scripts |
| `journalctl -u cron` | Queries Cron service journal entries |
| `nano` | Creates or edits text and script files |
| `chmod +x` | Adds executable permission to a script |
| `bash` | Executes Bash scripts |

## 4. Practical Procedure

### Task 1 — Inspect User Cron Jobs

Command executed:

```bash
crontab -l
```

**Purpose:**

This command displays scheduled Cron jobs belonging to the current user.

If no jobs are configured, the command may report that the user has no crontab.

To inspect root's scheduled jobs:

```bash
sudo crontab -l
```

**SOC Relevance:**

Unexpected scheduled tasks may indicate unauthorized automation or suspicious persistence mechanisms.

### Task 2 — Inspect System-Wide Cron Configuration

Command executed:

```bash
cat /etc/crontab
```

**Purpose:**

This file contains system-wide Cron scheduling configuration.

A typical Cron entry includes:

```text
minute hour day-of-month month day-of-week user command
```

For example:

```text
30 2 * * * root /usr/local/bin/maintenance.sh
```

This example represents a task scheduled to run at 02:30 every day as root. It is an illustrative example, not a task created during this lab.

### Task 3 — Investigate Cron Directories

Commands executed:

```bash
ls -lah /etc/cron.d/
```

```bash
ls -lah /etc/cron.daily/
```

**Purpose:**

These commands display files and scripts associated with system-wide scheduled tasks.

Common Cron directories include:

- `/etc/cron.d/`
- `/etc/cron.daily/`
- `/etc/cron.hourly/`
- `/etc/cron.weekly/`
- `/etc/cron.monthly/`

**SOC Relevance:**

Analysts should investigate unfamiliar scheduled scripts, unexpected execution schedules, unusual file permissions, and tasks running with elevated privileges.

### Task 4 — Inspect Cron Service Logs

Command executed:

```bash
journalctl -u cron -n 20 --no-pager
```

**Purpose:**

This command requests the latest 20 journal entries associated with the Cron service.

It can help identify scheduled task activity and service-related problems when the relevant logs are available.

### Task 5 — Create a Bash Monitoring Script

A Bash script was created to collect basic system information.

Create the file:

```bash
nano soc_check.sh
```

Add the following script:

```bash
#!/bin/bash

echo "===================================="
echo "       SOC SYSTEM MONITORING"
echo "===================================="

echo
echo "[1] CURRENT USER"
whoami

echo
echo "[2] USER IDENTITY"
id

echo
echo "[3] HOSTNAME"
hostname

echo
echo "[4] KERNEL INFORMATION"
uname -a

echo
echo "[5] SYSTEM UPTIME"
uptime

echo
echo "[6] NETWORK INTERFACES"
ip -br addr

echo
echo "[7] NETWORK ROUTING"
ip route

echo
echo "[8] LISTENING PORTS"
sudo ss -tulnp

echo
echo "[9] FAILED SSH LOGIN COUNT"

if [ -f /var/log/auth.log ]; then
    grep -c "Failed password" /var/log/auth.log
else
    echo "Authentication log file not available at /var/log/auth.log"
fi

echo
echo "===================================="
echo "       MONITORING COMPLETED"
echo "===================================="
```

Save the file and exit the editor.

**Script Explanation:**

| Script Component | Purpose |
|---|---|
| `#!/bin/bash` | Specifies Bash as the script interpreter |
| `echo` | Displays information in the terminal |
| `whoami` | Identifies the current user |
| `id` | Displays user and group identity |
| `hostname` | Displays the system hostname |
| `uname -a` | Displays kernel and system information |
| `uptime` | Displays system uptime and load information |
| `ip -br addr` | Displays network interfaces and addresses |
| `ip route` | Displays routing information |
| `sudo ss -tulnp` | Checks listening TCP and UDP sockets |
| `if [ -f ... ]` | Checks whether the authentication log file exists |
| `grep -c` | Counts matching failed-password entries |

**Important:** The script checks for `/var/log/auth.log` before searching it. If the file is unavailable, the script reports that limitation instead of presenting a misleading failed-login count.

### Task 6 — Make the Script Executable

Command executed:

```bash
chmod +x soc_check.sh
```

**Purpose:**

The `chmod +x` command adds executable permission to the script.

Verify the permission:

```bash
ls -l soc_check.sh
```

### Task 7 — Execute the Monitoring Script

Command executed:

```bash
./soc_check.sh
```

**Purpose:**

This executes the monitoring script and displays the collected information.

The script provides a simple overview of the system, user identity, network configuration, listening sockets, and authentication-log availability.

Some commands may require administrator privileges. If a command requests a password, enter the appropriate sudo password.

## 5. Observations and Findings

During this lab, the following activities were performed:

| Investigation Area | Observation |
|---|---|
| User Cron Jobs | Current user's scheduled jobs were inspected |
| Root Cron Jobs | Root user's scheduled jobs were inspected |
| System Cron Configuration | `/etc/crontab` was examined |
| Cron Directories | System-wide scheduled task directories were explored |
| Cron Logs | Cron service journal was queried |
| Bash Script | A system-monitoring script was created |
| Script Permissions | Executable permission was assigned |
| Script Execution | The monitoring script was executed |
| Authentication Log | The script included a check for the availability of `/var/log/auth.log` |

### Monitoring Script Limitations

The monitoring script is a basic learning exercise, not a complete security monitoring solution.

It does not automatically detect malware, confirm compromise, or replace a SIEM or endpoint detection platform.

Its failed-login check only searches `/var/log/auth.log` when that file exists. Other Linux environments may store authentication events in different locations or logging systems.

## 6. SOC Analyst Perspective

Cron and Bash automation are useful in security operations because they help analysts perform repetitive checks consistently.

### Security Risks Associated with Cron

Attackers may abuse scheduled tasks to maintain persistence on a compromised Linux system.

A SOC Analyst should investigate:

- Unknown scheduled scripts.
- Unexpected Cron entries.
- Tasks executing with root privileges.
- Unusual execution times.
- Scripts stored in suspicious directories.
- Unexpected modifications to Cron configuration.
- Commands that download or execute unfamiliar files.

### Real-World SOC Investigation

If an analyst discovers an unfamiliar scheduled task, a basic investigation may include:

**Step 1 — Inspect user Cron jobs**

```bash
crontab -l
```

**Step 2 — Inspect root Cron jobs**

```bash
sudo crontab -l
```

**Step 3 — Review system-wide configuration**

```bash
cat /etc/crontab
```

**Step 4 — Inspect scheduled task directories**

```bash
ls -lah /etc/cron.d/
ls -lah /etc/cron.daily/
```

**Step 5 — Investigate the suspicious script**

Review its contents, ownership, permissions, execution schedule, and purpose before deciding whether it is malicious.

**Important:** A scheduled task is not automatically malicious. Analysts must verify whether it is legitimate system maintenance or unauthorized activity.

## 7. Key Learning Outcomes

After completing this lab, I learned:

- How Linux schedules automated tasks using Cron.
- How to inspect user and root Cron jobs.
- How to investigate system-wide scheduled tasks.
- How to explore Cron configuration directories.
- How to query Cron service logs.
- How to create a Bash script.
- How to assign executable permissions.
- How to execute a monitoring script.
- How Bash automation can collect system information.
- How scheduled tasks can be abused for persistence.
- Why SOC Analysts should investigate unfamiliar automated tasks.

## 8. Conclusion

This lab introduced Linux task scheduling and Bash automation.

I explored Cron configuration, inspected scheduled task directories, created a basic system-monitoring script, and executed it to collect system and network information.

These skills are useful for SOC Analysts because automation improves investigation efficiency, while Cron analysis helps identify potentially suspicious scheduled activity.

**Lab 07 Status:** Cron investigation and Bash automation exercises completed and documented.

## 9. Evidence

Screenshots for this lab are stored in the Week 03 Screenshots directory.

| Screenshot | Description |
|---|---|
| `27-cron-scheduled-task-investigation.png` | User, root, and system Cron configuration |
| `28-system-wide-cron-investigation.png` | System-wide Cron directories and service logs |
| `29-bash-script-creation-and-execution.png` | Creation, permissions, and execution of the Bash script |
| `30-soc-security-monitoring-report.png` | Output of the SOC system-monitoring report |
