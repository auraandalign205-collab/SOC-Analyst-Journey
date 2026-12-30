# Week 03 – Linux Fundamentals for SOC Analysts

## Overview

Week 03 focused on Linux fundamentals and practical command-line skills required for Security Operations Center (SOC) analysts.

The objective was to understand how Linux systems work, investigate users and permissions, monitor processes and services, analyze system logs, inspect network activity, and perform basic automation using Bash scripts and cron jobs.

All practical activities were performed in a Kali Linux virtual machine using a hands-on learning approach.

## Learning Objectives

By completing this week, I developed practical knowledge of:

- Linux system architecture and basic concepts.
- Essential Linux commands and filesystem navigation.
- File permissions and ownership.
- Linux users, groups, and sudo privileges.
- Process and service investigation.
- Network interfaces, routing, and listening ports.
- Linux logs and authentication investigation.
- Cron jobs and scheduled tasks.
- Bash scripting and basic SOC automation.

## Daily Learning Breakdown

| Day | Topic | Key Learning |
|---|---|---|
| Day 01 | Linux Fundamentals | Linux environment, kernel, system information, and networking basics |
| Day 02 | Linux Commands and Navigation | Essential commands, directories, files, and filesystem navigation |
| Day 03 | Files and Permissions | File permissions, ownership, chmod, and permission analysis |
| Day 04 | Users, Groups and Sudo | User accounts, groups, identity, and privilege management |
| Day 05 | Processes and Services | Running processes, process trees, systemd, and service monitoring |
| Day 06 | Linux Logs and Investigation | System logs, authentication events, failed-login investigation, and journalctl |
| Day 07 | Cron, Bash and Automation | Scheduled tasks, Bash scripts, and basic security-monitoring automation |

## Practical Labs

Seven practical labs were completed to apply the concepts learned throughout the week.

| Lab | Practical Activity |
|---|---|
| Lab 01 | Linux System Reconnaissance |
| Lab 02 | Linux Filesystem and Essential Commands |
| Lab 03 | Linux Users, Groups and Permissions |
| Lab 04 | Linux Processes and Services |
| Lab 05 | Linux Network and Port Investigation |
| Lab 06 | Linux Logs and Authentication Investigation |
| Lab 07 | Cron and Bash Automation |

### Practical Skills Demonstrated

- Identifying the current user and system information.
- Inspecting Linux directories and files.
- Analyzing user accounts and group membership.
- Understanding file permissions.
- Identifying running processes and services.
- Inspecting network interfaces and routing tables.
- Checking listening ports and network connections.
- Investigating authentication and system logs.
- Examining scheduled cron tasks.
- Creating and executing Bash scripts.

## Screenshots and Practical Evidence

The `Screenshots/` folder contains 30 numbered screenshots documenting the practical work completed across all seven labs.

| Lab | Screenshot Evidence |
|---|---|
| Lab 01 | 01–04: System and network reconnaissance |
| Lab 02 | 05–08: Filesystem and command investigation |
| Lab 03 | 09–13: Users, groups, and file permissions |
| Lab 04 | 14–18: Processes and services |
| Lab 05 | 19–21: Network and port investigation |
| Lab 06 | 22–26: Logs and authentication investigation |
| Lab 07 | 27–30: Cron jobs and Bash automation |

These screenshots provide practical evidence of the commands executed and the investigation activities performed.

## Quiz and Assessment

The `Quiz/` folder contains:

**Week-03-Complete-Quiz-and-Assessment-Report.md**

It includes:
- A 70-question general revision quiz covering all seven learning days.
- Answers for each question.
- A final Linux SOC assessment result.

### Recorded Assessment Results

| Assessment | Result |
|---|---:|
| Final Linux SOC Assessment | 20/20 (100%) |
| Linux Security Revision – Lesson 5 | 10/10 (100%) |
| Day 07 Assessment | 100/100 (100%) |

## Tools and Environment

| Tool | Purpose |
|---|---|
| Kali Linux | Linux learning and practical investigation environment |
| Oracle VirtualBox | Virtual machine environment |
| Linux Terminal | Command execution and system investigation |
| Bash | Shell scripting and automation |
| systemctl | Service investigation and management |
| journalctl | System and service log investigation |
| ss | Network socket and port investigation |
| GitHub | Documentation and portfolio management |

## SOC Analyst Relevance

Linux knowledge is important for SOC analysts because many servers, security tools, and infrastructure systems run on Linux.

The skills practiced during this week support common SOC responsibilities, including:

- Investigating suspicious user activity.
- Reviewing authentication events.
- Identifying unusual processes and services.
- Checking network connections and listening ports.
- Analyzing system errors and security-related logs.
- Recognizing unexpected scheduled tasks.
- Using scripts to automate repetitive investigation tasks.

## Challenges and Observations

During practical investigations, some expected log files and utilities were not available in the Kali Linux environment.

For example, `/var/log/auth.log` was not present, and the `lastb` and `lastlog` commands were unavailable.

Alternative investigation methods, including `journalctl`, were explored where applicable.

This demonstrated an important practical lesson: Linux distributions can use different logging configurations and installed utilities, so analysts must adapt their investigation methods to the available environment.

## Week 03 Completion Summary

Week 03 strengthened my Linux command-line knowledge and introduced practical system investigation techniques relevant to SOC operations.

By completing seven daily learning topics, seven practical labs, 30 evidence screenshots, and the combined revision quiz, I developed a stronger foundation for Linux-based security monitoring and investigation.

**Status:** Completed

**Next Step:** Week 04 – Windows Fundamentals for SOC Analysts.
