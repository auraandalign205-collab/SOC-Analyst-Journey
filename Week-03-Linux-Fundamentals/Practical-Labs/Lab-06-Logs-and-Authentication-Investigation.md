# Lab 06 — Linux Logs and Authentication Investigation

## 1. Lab Overview

| Field | Details |
|---|---|
| Lab Number | 06 |
| Lab Title | Linux Logs and Authentication Investigation |
| Operating System | Kali Linux |
| Category | Linux Security / Log Analysis |
| Difficulty | Beginner |
| Focus | System logs, SSH authentication, failed login investigation, and login history |

## 2. Objective

The objective of this lab was to explore Linux system logs and investigate authentication-related information using command-line tools.

Logs are important in Security Operations Center (SOC) environments because they provide records of system activity, authentication attempts, service events, and possible security incidents.

The lab focused on:

- Exploring the Linux log directory.
- Investigating SSH-related log information.
- Checking for failed authentication attempts.
- Reviewing system and service logs.
- Exploring available login-history commands.
- Understanding how logs support security investigations.

## 3. Tools and Commands Used

| Command | Purpose |
|---|---|
| `ls -lah /var/log/` | Lists files and directories in the system log directory |
| `grep` | Searches text for matching patterns |
| `journalctl` | Reads logs collected by the systemd journal |
| `last` | Displays login history |
| `lastb` | Attempts to display failed login records |
| `lastlog` | Attempts to display the last login of users |
| `lastlog2` | Alternative last-login utility on systems that provide it |

## 4. Practical Procedure

### Task 1 — Explore the Linux Log Directory

Command executed:

```bash
ls -lah /var/log/
```

**Purpose:**

This command displays the contents of the `/var/log/` directory.

Linux systems store different types of logs in this location, depending on the distribution and logging configuration.

Examples include:

- System logs.
- Authentication logs.
- Package-management logs.
- Service-related logs.
- Application logs.

**SOC Relevance:**

An analyst should first understand which log files and logging sources are available before beginning an investigation.

### Task 2 — Investigate SSH Authentication Logs

Command attempted:

```bash
sudo grep -i sshd /var/log/auth.log
```

**Purpose:**

This command searches the authentication log for entries containing `sshd`, which is associated with the SSH service.

On some Linux distributions, authentication events may be stored in `/var/log/auth.log`.

**Alternative Investigation:**

The following command was also used:

```bash
sudo journalctl -u ssh --no-pager -n 50
```

**Purpose:**

This command requests the most recent 50 journal entries associated with the SSH service.

The `--no-pager` option displays the output directly in the terminal.

**Practical Observation:**

The `/var/log/auth.log` file was not present in the Kali environment during this exercise.

The journal query returned:

```text
-- No entries --
```

This means the queried SSH service journal contained no entries in that result. It does not prove that no authentication activity occurred.

### Task 3 — Check for Failed Login Attempts

Commands attempted:

```bash
sudo grep "Failed password" /var/log/auth.log
```

To count matching entries:

```bash
sudo grep -c "Failed password" /var/log/auth.log
```

**Purpose:**

These commands search for and count log entries containing the phrase `Failed password`.

Such entries can help identify unsuccessful SSH password-authentication attempts when the relevant logs are available.

**Important Limitation:**

Because `/var/log/auth.log` was absent in this environment, these commands could not provide a failed-login count from that file.

A missing log file must not be interpreted as zero failed login attempts.

### Task 4 — Investigate System and Service Logs

Commands executed:

```bash
journalctl -p err -n 20 --no-pager
```

```bash
journalctl -u ssh -n 20 --no-pager
```

**Purpose:**

- `journalctl -p err` displays journal entries at error priority.
- `-n 20` limits the output to the latest 20 entries.
- `journalctl -u ssh` filters journal entries associated with the SSH service.

**SOC Relevance:**

System and service logs can help analysts investigate service failures, configuration problems, and unexpected system behavior.

### Task 5 — Review Login History

Commands attempted:

```bash
last
```

```bash
sudo lastb
```

```bash
lastlog
```

**Purpose:**

- `last` displays recorded login sessions.
- `lastb` is used to display failed login attempts when the required records and utility are available.
- `lastlog` displays last-login information for user accounts on systems that provide it.

**Practical Observation:**

The `lastb` and `lastlog` commands were not available in the environment. The terminal suggested `lastlog2` as an alternative for last-login information.

This demonstrated that command availability can differ between Linux distributions and versions.

## 5. Observations and Findings

| Investigation Area | Observation |
|---|---|
| Log Directory | The `/var/log/` directory was inspected |
| Authentication Log | `/var/log/auth.log` was not present |
| SSH Journal | The SSH journal query returned `-- No entries --` |
| Failed Login Search | A failed-login count could not be obtained from the missing authentication log |
| System Error Logs | System error logs were queried using `journalctl` |
| Login History | The `last` command was used to review login history |
| Failed Login History | `lastb` was not installed |
| Last Login Information | `lastlog` was not installed; `lastlog2` was suggested |

### Important Investigation Note

Linux distributions do not always store authentication events in the same location.

Some systems use traditional log files, while others rely primarily on the systemd journal. The availability of commands such as `lastb` and `lastlog` also depends on installed packages and system configuration.

A SOC Analyst should identify the available logging sources before drawing conclusions.

## 6. SOC Analyst Perspective

Authentication logs are valuable during investigations involving:

- Repeated failed login attempts.
- Possible brute-force activity.
- Unexpected successful logins.
- Suspicious SSH access.
- Unusual login times.
- Unexpected user accounts.
- Unauthorized access attempts.

### Example SOC Investigation Workflow

If a security alert reports repeated SSH login failures, an analyst can:

**Step 1 — Identify available authentication logs**

```bash
ls -lah /var/log/
```

**Step 2 — Search traditional authentication logs if available**

```bash
sudo grep -i "Failed password" /var/log/auth.log
```

**Step 3 — Check SSH service journal entries**

```bash
sudo journalctl -u ssh --no-pager -n 50
```

**Step 4 — Review login history**

```bash
last
```

**Step 5 — Correlate the evidence**

Compare timestamps, usernames, source IP addresses, service events, and other available records.

**Important:** A failed login is not automatically evidence of a successful compromise. Analysts must correlate multiple sources and distinguish failed attempts from successful authentication events.

## 7. Key Learning Outcomes

After completing this lab, I learned:

- How to explore the Linux log directory.
- How to search log files using `grep`.
- How to investigate SSH-related journal entries.
- How to query system logs using `journalctl`.
- How to search for failed authentication attempts.
- How to review login history.
- Why authentication logs are important during SOC investigations.
- Why missing logs and unavailable commands must be documented accurately.
- How Linux logging configurations can differ between distributions.

## 8. Conclusion

This lab introduced Linux log analysis and authentication investigation using tools such as `grep`, `journalctl`, and login-history utilities.

I explored the available logging sources, attempted to investigate SSH authentication activity, and reviewed system and login history information.

The practical exercise also demonstrated an important investigation principle: missing logs or unavailable utilities do not prove that an event never occurred.

Accurate SOC investigations require understanding the available evidence, documenting limitations, and avoiding unsupported conclusions.

**Lab 06 Status:** Log and authentication investigation exercises completed and documented, with environment limitations recorded.

## 9. Evidence

Screenshots for this lab are stored in the Week 03 Screenshots directory.

| Screenshot | Description |
|---|---|
| `22-linux-log-directory-investigation.png` | Investigation of the `/var/log/` directory |
| `23-ssh-authentication-log-investigation.png` | SSH authentication log and journal investigation |
| `24-failed-login-investigation.png` | Search for failed authentication attempts |
| `25-system-and-service-log-investigation.png` | System error and SSH service log investigation |
| `26-login-history-investigation.png` | Login history and last-login command investigation |
