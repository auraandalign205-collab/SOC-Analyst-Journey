# Day 07 — Cron, Bash Scripting and Automation

## 1. Learning Objectives

By the end of this lesson, I should be able to:

- Explain cron and scheduled tasks.
- Understand crontab syntax.
- Identify user-level and system-wide cron jobs.
- Explain Bash scripting.
- Create and execute a basic Bash script.
- Understand variables, commands, conditions, and loops.
- Use scripts to automate repetitive system checks.
- Identify suspicious scheduled tasks from a SOC perspective.

---

## 2. What Is Task Scheduling?

Task scheduling means configuring a computer to execute a task automatically at a specific time or interval.

Examples:

- Run a backup every day.
- Check disk space every hour.
- Generate a system report.
- Clean temporary files.
- Run a security monitoring script.

Linux provides different scheduling mechanisms. One common mechanism is **cron**.

### Why Is Task Scheduling Important?

It helps administrators automate repetitive work and ensures that important tasks run regularly.

For SOC Analysts, scheduled tasks are important because attackers may abuse them to maintain access to a compromised system.

**Memory frame:**

Task scheduling = Automatically execute tasks at configured times.

---

## 3. What Is Cron?

Cron is a time-based job scheduler used in many Linux systems.

It executes configured commands or scripts according to a schedule.

A scheduled task managed by cron is commonly called a **cron job**.

Examples:

- Run a script every day at midnight.
- Run a monitoring command every five minutes.
- Perform a backup every Sunday.
- Generate a report every month.

### Check Cron Service Status

```bash
systemctl status cron
```

On some Linux distributions, the service may be named `crond` instead:

```bash
systemctl status crond
```

Check whether cron is installed:

```bash
which cron
```

---

## 4. What Is Crontab?

Crontab means cron table.

It contains scheduled commands that cron executes.

Display the current user's scheduled jobs:

```bash
crontab -l
```

Edit the current user's cron jobs:

```bash
crontab -e
```

Display root's scheduled jobs:

```bash
sudo crontab -l
```

Edit root's scheduled jobs:

```bash
sudo crontab -e
```

Remove the current user's crontab:

```bash
crontab -r
```

**Warning:** `crontab -r` removes the current user's entire crontab. Do not execute it during routine investigation or practice unless you intentionally want to delete those scheduled jobs.

---

## 5. Understanding Cron Syntax

A standard user crontab entry contains five time fields followed by a command.

```text
* * * * * command
```

The five fields represent:

| Field | Meaning | Common range |
|---|---|---|
| 1 | Minute | 0–59 |
| 2 | Hour | 0–23 |
| 3 | Day of month | 1–31 |
| 4 | Month | 1–12 |
| 5 | Day of week | 0–7 |

In many cron implementations, both 0 and 7 represent Sunday.

### Example 1 — Every Minute

```bash
* * * * * command
```

### Example 2 — Every Day at Midnight

```bash
0 0 * * * command
```

### Example 3 — Every Hour

```bash
0 * * * * command
```

### Example 4 — Every Five Minutes

```bash
*/5 * * * * command
```

### Example 5 — Every Sunday at 2:30 AM

```bash
30 2 * * 0 command
```

### Example 6 — Every Day at 9:00 AM

```bash
0 9 * * * command
```

**Important:** System-wide cron files commonly include an additional username field. Do not confuse their format with a normal user crontab.

---

## 6. System-Wide Scheduled Tasks

Linux also supports scheduled tasks configured outside individual user crontabs.

Important locations include:

| Location | Purpose |
|---|---|
| `/etc/crontab` | Main system-wide cron configuration |
| `/etc/cron.d/` | Additional system-wide cron job definitions |
| `/etc/cron.hourly/` | Scripts scheduled hourly |
| `/etc/cron.daily/` | Scripts scheduled daily |
| `/etc/cron.weekly/` | Scripts scheduled weekly |
| `/etc/cron.monthly/` | Scripts scheduled monthly |

Inspect the main configuration:

```bash
cat /etc/crontab
```

List files in the cron directory:

```bash
ls -lah /etc/cron.d/
```

Inspect daily scheduled scripts:

```bash
ls -lah /etc/cron.daily/
```

### Why Are These Locations Important?

A SOC Analyst should investigate scheduled tasks because an attacker may create an unauthorized job to:

- Execute malicious scripts periodically.
- Re-establish access.
- Run unauthorized commands.
- Collect information repeatedly.
- Maintain persistence after a system restart.

---

## 7. What Is Bash?

Bash stands for **Bourne Again Shell**.

It is a command-line shell commonly used in Linux.

Bash allows users to:

- Execute commands.
- Manage files and directories.
- Create scripts.
- Automate repetitive tasks.
- Use conditions and loops.
- Process command output.

Check the current shell:

```bash
echo $SHELL
```

Check the Bash version:

```bash
bash --version
```

### What Is a Bash Script?

A Bash script is a text file containing commands that Bash can execute.

Instead of typing commands individually, we can place them inside a script and execute them together.

Example:

```bash
#!/bin/bash

echo "Linux SOC Monitoring"
whoami
hostname
date
uptime
```

The first line is called a **shebang**.

It tells the operating system which interpreter should execute the script.

---

## 8. Creating a Bash Script

Let's create a simple script.

### Step 1 — Create a File

```bash
nano system_check.sh
```

### Step 2 — Add Script Content

```bash
#!/bin/bash

echo "===== SYSTEM INFORMATION ====="

echo "Current User:"
whoami

echo "Hostname:"
hostname

echo "Current Date:"
date

echo "System Uptime:"
uptime

echo "IP Address:"
ip -br addr

echo "===== CHECK COMPLETE ====="
```

### Step 3 — Save the File

In Nano:

1. Press `CTRL + O`.
2. Press `Enter`.
3. Press `CTRL + X`.

### Step 4 — Give Execute Permission

```bash
chmod +x system_check.sh
```

### Step 5 — Execute the Script

```bash
./system_check.sh
```

Alternative:

```bash
bash system_check.sh
```

### What Does chmod +x Do?

It adds execute permission to the file.

Without execute permission, running the script directly using `./system_check.sh` may fail.

---

## 9. Bash Variables

Variables store values that can be reused inside scripts.

Example:

```bash
#!/bin/bash

username="SOC Analyst"
echo "Welcome $username"
```

Output:

```text
Welcome SOC Analyst
```

### Important Rules

- Do not put spaces around `=` when assigning a simple variable.
- Use `$` to access a variable's value.
- Variable names are case-sensitive.

Example:

```bash
name="Kali"
echo "$name"
```

### Command Substitution

A script can store command output inside a variable.

Example:

```bash
current_user=$(whoami)

echo "Current user: $current_user"
```

The command runs first, and its output is stored in the variable.

---

## 10. Bash Conditions

Conditions allow scripts to make decisions.

The `if` statement executes commands when a condition is true.

Example:

```bash
#!/bin/bash

if [ -f /etc/passwd ]; then
    echo "The file exists."
else
    echo "The file does not exist."
fi
```

### Common File Tests

| Test | Meaning |
|---|---|
| `-f` | File exists and is a regular file |
| `-d` | Directory exists |
| `-e` | Path exists |
| `-r` | File is readable |
| `-w` | File is writable |
| `-x` | File is executable |

### Numeric Comparisons

| Operator | Meaning |
|---|---|
| `-eq` | Equal |
| `-ne` | Not equal |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-ge` | Greater than or equal |
| `-le` | Less than or equal |

Example:

```bash
#!/bin/bash

number=10

if [ "$number" -gt 5 ]; then
    echo "Number is greater than 5."
else
    echo "Number is 5 or less."
fi
```

---

## 11. Bash Loops

Loops repeat commands automatically.

Two common Bash loops are `for` and `while`.

### For Loop

Example:

```bash
#!/bin/bash

for number in 1 2 3 4 5
do
    echo "Number: $number"
done
```

The loop executes once for each value.

### While Loop

Example:

```bash
#!/bin/bash

counter=1

while [ "$counter" -le 5 ]
do
    echo "Counter: $counter"
    counter=$((counter + 1))
done
```

The loop continues while its condition is true.

### Why Are Loops Useful?

Loops can automate repetitive security tasks such as:

- Checking multiple files.
- Reviewing several user accounts.
- Processing log entries.
- Checking multiple system services.

---

## 12. Bash Exit Codes

An exit code tells us whether a command or script completed successfully.

Check the exit code of the most recently executed command:

```bash
echo $?
```

Common convention:

| Exit code | Meaning |
|---|---|
| `0` | Success |
| Non-zero | Failure or another defined status |

Example:

```bash
ls /etc
echo $?
```

A successful `ls` command normally returns `0`.

**Important:** Individual commands can define their own non-zero exit codes. A non-zero code does not always mean the same type of failure.

---

## 13. Automating SOC Checks with Bash

SOC Analysts can use scripts to collect system information and assist with repetitive checks.

A basic monitoring script might collect:

- Current user.
- User identity and group membership.
- Hostname.
- Kernel information.
- System uptime.
- Network interfaces.
- Routing information.
- Listening network ports.
- Authentication-related log information, when available.

Example:

```bash
#!/bin/bash

echo "===== SOC SECURITY CHECK ====="

echo
echo "[1] Current User"
whoami

echo
echo "[2] User Identity"
id

echo
echo "[3] Hostname"
hostname

echo
echo "[4] Kernel Information"
uname -a

echo
echo "[5] System Uptime"
uptime

echo
echo "[6] Network Interfaces"
ip -br addr

echo
echo "[7] Routing Information"
ip route

echo
echo "[8] Listening Ports"
sudo ss -tulnp

echo
echo "[9] Authentication Log Check"

if [ -f /var/log/auth.log ]; then
    echo "Authentication log found."
    sudo grep -c "Failed password" /var/log/auth.log
else
    echo "Authentication log not found."
    echo "Check the system journal or configured logging service."
fi

echo
echo "===== SOC CHECK COMPLETE ====="
```

This is a basic information-collection script, not a complete intrusion-detection system.

The script may request your password when it reaches a command requiring administrator privileges.

---

## 14. Cron and Bash Together

Cron and Bash can work together to execute scripts automatically.

For example, suppose we have a script:

```bash
/home/user/system_check.sh
```

We want to execute it every day at 9:00 AM.

A user crontab entry could be:

```bash
0 9 * * * /home/user/system_check.sh
```

This means:

- Minute: 0
- Hour: 9
- Day of month: Every day
- Month: Every month
- Day of week: Every day of the week

Use absolute paths in scheduled jobs because cron may run with a different working directory and environment from your interactive terminal.

To save output to a file:

```bash
0 9 * * * /home/user/system_check.sh >> /home/user/system_check.log 2>&1
```

Here:

- `>>` appends output to the file.
- `2>&1` sends error output to the same destination.

---

## 15. Security Risks of Cron Jobs and Scripts

Scheduled tasks and scripts are useful, but they can also be abused.

### Suspicious Cron Activity

Look for:

- Unknown scheduled jobs.
- Commands running from unusual directories.
- Scripts with suspicious names.
- Unexpected jobs belonging to privileged users.
- Jobs that repeatedly execute unfamiliar programs.

### Suspicious Bash Scripts

Look for:

- Unknown scripts in sensitive locations.
- Unexpected changes to system files.
- Scripts with unusual permissions.
- Commands that download or execute unknown content.
- Scripts that hide their activity or repeatedly restart processes.

### SOC Investigation Questions

1. Who created the scheduled task?
2. Which account executes it?
3. What command or script does it run?
4. Where is the script stored?
5. When was it created or modified?
6. Is its execution expected?
7. Is there evidence of related suspicious activity?

**Important:** A cron job or script is not automatically malicious. Validate ownership, purpose, timing, and related system activity.

---

## 16. Important Commands — Quick Revision

| Command | Purpose |
|---|---|
| `crontab -l` | List current user's cron jobs |
| `crontab -e` | Edit current user's cron jobs |
| `sudo crontab -l` | List root's cron jobs |
| `cat /etc/crontab` | Read system-wide cron configuration |
| `ls -lah /etc/cron.d/` | Inspect additional cron definitions |
| `systemctl status cron` | Check cron service status |
| `echo $SHELL` | Display the current shell |
| `bash --version` | Display Bash version |
| `nano script.sh` | Create or edit a script |
| `chmod +x script.sh` | Add execute permission |
| `./script.sh` | Execute a script |
| `echo $variable` | Display a variable's value |
| `echo $?` | Display the previous command's exit code |
| `if` | Execute commands based on a condition |
| `for` | Repeat commands for a sequence |
| `while` | Repeat commands while a condition is true |

---

## 17. Day 07 Revision Points

1. Cron is a time-based job scheduler.
2. A cron job is a scheduled task.
3. Crontab stores scheduled commands.
4. Standard user crontab entries use five time fields.
5. `/etc/crontab` and `/etc/cron.d/` contain system-wide scheduling configuration.
6. Bash is a commonly used Linux shell.
7. A Bash script contains commands that can be executed together.
8. The shebang identifies the script interpreter.
9. `chmod +x` adds execute permission.
10. Variables store reusable values.
11. Conditions allow scripts to make decisions.
12. Loops repeat commands.
13. Exit code `0` commonly indicates success.
14. Cron and Bash can automate recurring SOC checks.
15. Attackers may abuse scheduled tasks for persistence.

---

## 18. Day 07 Completion Checklist

- [ ] Understand task scheduling.
- [ ] Understand cron and cron jobs.
- [ ] Understand crontab syntax.
- [ ] Identify user-level cron jobs.
- [ ] Identify system-wide cron locations.
- [ ] Understand Bash and Bash scripts.
- [ ] Create and execute a Bash script.
- [ ] Understand variables and command substitution.
- [ ] Understand conditions.
- [ ] Understand for and while loops.
- [ ] Understand exit codes.
- [ ] Understand cron and Bash automation.
- [ ] Identify suspicious scheduled tasks.
- [ ] Understand how automation supports SOC work.

---

## 19. Week 03 Final Summary

During Week 03, I studied Linux fundamentals and learned how Linux systems operate from a SOC Analyst's perspective.

The seven days covered:

| Day | Topic |
|---|---|
| Day 01 | Linux Fundamentals |
| Day 02 | Linux Commands and Navigation |
| Day 03 | Filesystem and Permissions |
| Day 04 | Users, Groups and Sudo |
| Day 05 | Processes and Services |
| Day 06 | Linux Logs and Investigation |
| Day 07 | Cron, Bash Scripting and Automation |

### Core SOC Skills Developed

- Linux command-line navigation.
- System and user identification.
- File and permission investigation.
- User and privilege analysis.
- Process and service investigation.
- Log analysis and authentication investigation.
- Scheduled-task investigation.
- Basic Bash scripting and automation.

### Final Memory Frame

**Understand the system → Identify users → Check permissions → Investigate processes → Analyze logs → Inspect scheduled tasks → Automate security checks.**

**Week 03: Linux Fundamentals — Theory Notes Completed.**

Practical lab completion, screenshot organization, GitHub documentation, and the consolidated quiz and assessment report should be maintained separately and documented according to the work actually completed.
