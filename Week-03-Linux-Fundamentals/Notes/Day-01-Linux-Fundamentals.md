# Day 01 — Linux Fundamentals
## Week 03: Linux for SOC Analysts

---

## 1. Learning Objectives

The purpose of this lesson is to understand Linux from the beginning and learn why it is an important operating system for cybersecurity professionals, especially Security Operations Center (SOC) Analysts.

By the end of this lesson, I should be able to:

- Explain what Linux is and why it is used.
- Understand why Linux knowledge is important in cybersecurity.
- Identify the main components of Linux architecture.
- Explain the relationship between hardware, kernel, shell, applications and users.
- Understand Linux distributions and their differences.
- Compare Linux and Windows.
- Differentiate between CLI, GUI, terminal, shell and kernel.
- Understand important Linux terminology used during security investigations.

# 2. What Is Linux?

Linux is an open-source, Unix-like operating system built around the Linux kernel.

An operating system (OS) is system software that manages computer hardware and software resources. It provides an environment in which applications can run and users can interact with the computer.

Linux manages important computer resources, including:

- CPU and memory.
- Storage devices.
- Files and directories.
- Running processes.
- Network interfaces.
- User accounts and permissions.
- Hardware devices.

### 2.1 What Does Open Source Mean?

Open source means that the source code of software is available for people to inspect, study, modify and redistribute according to its licence.

This is important because:

- Developers can examine how software works.
- Security researchers can inspect code for weaknesses.
- Organizations can customize systems.
- Developers around the world can contribute improvements.

Open source does not automatically mean that software is secure. Security still depends on proper development, configuration, updates and monitoring.

### 2.2 What Is the Linux Kernel?

The kernel is the central component of the operating system.

It acts as the bridge between software and computer hardware.

Its responsibilities include:

- Process management.
- Memory management.
- Device management.
- CPU scheduling.
- Filesystem operations.
- Network communication.
- Access control and other security mechanisms.

**Important:** Linux technically refers to the kernel. A complete Linux operating system normally combines the kernel with system utilities, libraries, applications and other software.

# 3. Why Is Linux Important in Cybersecurity?

Linux is widely used in cybersecurity because many servers, cloud environments, security tools and infrastructure systems run Linux.

A SOC Analyst must understand Linux because security investigations often involve examining systems that use it.

### 3.1 Linux in Servers

Organizations use Linux servers to host:

- Websites.
- Databases.
- Applications.
- Authentication services.
- Internal business systems.
- Network services.

If an attacker compromises a server, an analyst may need to investigate its user activity, processes, services, network connections and logs.

### 3.2 Linux in Cloud Environments

Many cloud workloads use Linux-based virtual machines and servers.

SOC Analysts may investigate:

- Suspicious access to cloud-hosted servers.
- Unexpected processes.
- Unauthorized user accounts.
- Unusual network connections.
- Changes to system configurations.

### 3.3 Linux in Security Tools

Many cybersecurity tools are available on Linux.

Examples include:

- Wireshark — network traffic analysis.
- Nmap — network discovery and port scanning.
- Metasploit — security testing framework.
- Burp Suite — web application security testing.
- Zeek — network security monitoring.
- Suricata — network threat detection.

Kali Linux provides many security-related tools in one distribution.

### 3.4 Linux in SOC Investigations

A SOC Analyst may use Linux knowledge to investigate:

| Security Situation | What the Analyst Investigates |
|---|---|
| Suspicious login | Authentication activity and login records |
| Unauthorized access | User accounts and permissions |
| Suspicious process | Running processes and their behaviour |
| Unexpected network activity | Network connections and listening services |
| Possible malware | Suspicious files and processes |
| Privilege escalation | Unauthorized attempts to obtain higher privileges |
| Persistence | Mechanisms that allow suspicious activity to survive restarts |

### 3.5 Example: Suspicious SSH Login

Imagine an organization receives an alert about unusual login activity on a Linux server.

The SOC Analyst needs to understand:

1. Which account was targeted?
2. Was the login successful or unsuccessful?
3. Was the access authorized?
4. Did the account perform unusual activities?
5. Were suspicious processes started?
6. Did the system establish unexpected network connections?

This example demonstrates why Linux fundamentals are important before learning advanced log analysis and incident investigation.

# 4. Linux Architecture

Linux architecture describes how different components work together to operate a computer.

The main components studied in this lesson are:

1. Hardware
2. Kernel
3. Shell
4. Applications
5. User

### 4.1 Hardware

Hardware refers to the physical components of a computer.

Examples:

- CPU.
- RAM.
- Hard drive or SSD.
- Network interface card.
- Keyboard and mouse.
- Display.

The operating system manages these resources so that applications can use them.

### 4.2 Kernel

The kernel manages communication between software and hardware.

For example:

- When an application needs memory, the kernel manages memory allocation.
- When a process needs CPU time, the kernel schedules it.
- When a program needs to access a storage device, the kernel coordinates the operation.

The kernel also enforces important security boundaries between processes and users.

### 4.3 Shell

The shell is a command interpreter that provides an interface between the user and the operating system.

A user enters commands through the shell. The shell interprets those commands and requests the necessary operations from the operating system.

Examples of Linux shells include:

- Bash.
- Zsh.
- Fish.
- Dash.

The shell is not the kernel. They perform different responsibilities.

### 4.4 Applications

Applications are software programs that perform specific tasks.

Examples include:

- Web browsers.
- Text editors.
- Security tools.
- File managers.
- System monitoring applications.

Applications rely on operating-system services to access hardware and other resources.

### 4.5 User

A user is an account or identity through which a person or service interacts with the operating system.

Linux supports multiple users, each of whom can have different permissions.

This separation helps protect files, processes and system resources.

## 4.6 How Linux Components Work Together

The basic interaction can be represented as:

**User → Applications / Shell → Kernel → Hardware**

Explanation:

1. A user interacts with an application or shell.
2. The application or shell requests an operation.
3. The kernel manages the request and checks relevant permissions.
4. The kernel communicates with hardware when necessary.
5. The result is returned to the application or user.

This separation is important for security because ordinary applications should not have unrestricted direct access to hardware or protected system resources.

# 5. Linux Distributions

A Linux distribution, commonly called a distro, is a complete operating system built around the Linux kernel.

A distribution generally includes:

- Linux kernel.
- System utilities.
- Software libraries.
- Package management tools.
- Applications.
- Configuration tools.
- Desktop environment or command-line environment.

Different distributions are designed for different purposes.

## 5.1 Kali Linux

Kali Linux is a Debian-based distribution developed for penetration testing, digital forensics and security-related work.

Common uses:

- Penetration testing.
- Security assessments.
- Network analysis.
- Digital forensics.
- Security tool experimentation.

It includes many pre-installed cybersecurity tools.

**SOC relevance:** Kali is useful for learning security tools and understanding attacker techniques in authorized environments.

## 5.2 Ubuntu

Ubuntu is a popular Linux distribution based on Debian.

Common uses:

- Desktop computing.
- Servers.
- Cloud infrastructure.
- Software development.
- General-purpose computing.

**SOC relevance:** Understanding Ubuntu helps analysts work with Linux servers and cloud environments.

## 5.3 Debian

Debian is a community-developed Linux distribution known for its stability and extensive software repositories.

Common uses:

- Servers.
- Desktop systems.
- Development environments.
- Infrastructure systems.

Kali Linux and Ubuntu are both based on Debian.

**SOC relevance:** Debian knowledge is useful because several Linux systems and distributions share Debian-related package management and system conventions.

## 5.4 Red Hat Enterprise Linux (RHEL)

RHEL is an enterprise Linux distribution developed by Red Hat.

Common uses:

- Enterprise servers.
- Corporate infrastructure.
- Data centres.
- Business-critical applications.

**SOC relevance:** Many organizations use enterprise Linux environments, so analysts benefit from understanding the general Linux concepts used in these systems.

## 5.5 Distribution Comparison

| Distribution | Main Purpose | Common Environment |
|---|---|---|
| Kali Linux | Security testing and forensics | Cybersecurity labs |
| Ubuntu | General-purpose computing | Desktop, server and cloud |
| Debian | Stability and general-purpose use | Servers and desktops |
| RHEL | Enterprise computing | Corporate infrastructure |

**Important:** These distributions share the Linux kernel foundation, but they can differ in package management, default configurations, release models, tools and support.

# 6. Linux vs Windows

Linux and Windows are both operating systems, but they differ in development models, administration, software ecosystems and common usage.

| Feature | Linux | Windows |
|---|---|---|
| Development model | Mostly open-source ecosystem | Primarily proprietary |
| Customization | Highly customizable | Customizable, with more vendor-controlled components |
| Administration | Commonly uses CLI and GUI | Commonly uses GUI and PowerShell |
| Permissions | User, group and permission-based access controls | User accounts, groups and access control lists |
| File paths | Commonly use `/` | Commonly use `\` |
| Software installation | Package managers and other methods | Installers, package managers and Microsoft Store |
| Common environments | Servers, cloud and security systems | Desktops, business systems and servers |
| Security monitoring | Logs, processes, services and system tools | Event Logs, processes, services and security tools |

### 6.1 Important Differences

**Open-source ecosystem:** Linux distributions generally provide open-source components, whereas Windows is primarily proprietary software.

**Administration:** Linux administration often involves the command line. Windows administration can use graphical tools and PowerShell.

**Filesystem paths:** Linux commonly uses forward slashes in paths, while Windows commonly uses backslashes.

**Permissions:** Both operating systems provide access-control mechanisms, but their implementations and administration methods differ.

**Important SOC lesson:** A SOC Analyst should understand both operating systems because organizations commonly operate mixed Windows and Linux environments.

# 7. Important Linux Terminology

These terms form the foundation for understanding Linux administration and security investigations.

### 7.1 Operating System (OS)

System software that manages hardware and provides services for applications.

### 7.2 Kernel

The central component of an operating system responsible for managing hardware and system resources.

### 7.3 Shell

A command interpreter that allows users to interact with the operating system through commands.

### 7.4 Terminal

A terminal is an interface through which a user interacts with a command-line environment.

A terminal emulator provides a graphical window for accessing a shell.

**Remember:** Terminal and shell are related but not the same thing.

### 7.5 CLI — Command-Line Interface

A text-based interface where users interact with a computer by entering commands.

Advantages:

- Efficient administration.
- Automation.
- Remote system management.
- Detailed system control.

### 7.6 GUI — Graphical User Interface

A visual interface that allows users to interact through windows, icons, menus and buttons.

Examples include desktop environments and graphical file managers.

### 7.7 Root

Root has two important meanings in Linux:

- **Root user:** The superuser account with extensive administrative privileges.
- **Root directory (`/`):** The top-level directory of the Linux filesystem.

Do not confuse the root user with the root directory.

### 7.8 User

An account representing a person or service interacting with the operating system.

Different users can have different access permissions.

### 7.9 Distribution (Distro)

A complete Linux operating system built around the Linux kernel with additional software and utilities.

### 7.10 Process

A process is an instance of a running program.

Examples:

- A running web browser.
- A background system service.
- A security monitoring application.

Processes are important during investigations because suspicious processes may indicate unauthorized activity.

### 7.11 Filesystem

A filesystem is the method used by an operating system to organize, store and retrieve files and directories.

Linux provides a hierarchical filesystem structure.

### 7.12 Permissions

Permissions determine what actions a user or group can perform on a file or directory.

Common permission categories include:

- Read.
- Write.
- Execute.

Permissions help prevent unauthorized access and modification.

# 8. Security Concepts Introduced in Day 01

The following concepts connect Linux fundamentals with SOC responsibilities.

### 8.1 Authentication

Authentication verifies the identity of a user or system attempting to access a resource.

Example: A user signing in to a Linux server using an account and password.

### 8.2 Authorization

Authorization determines what an authenticated user is allowed to access or perform.

Authentication answers: **Who are you?**

Authorization answers: **What are you allowed to do?**

### 8.3 Privilege

A privilege is a level of access that allows an account or process to perform particular operations.

Administrative privileges must be controlled carefully.

### 8.4 Privilege Escalation

Privilege escalation occurs when an attacker obtains permissions higher than those originally available to them.

Example: An attacker with ordinary user access attempts to obtain administrative privileges.

### 8.5 Malware

Malware is malicious software designed to perform unauthorized or harmful activities.

In a Linux investigation, analysts may need to examine suspicious files, processes, network activity and system changes.

### 8.6 Security Monitoring

Security monitoring involves observing system activity to identify suspicious behaviour, security incidents and policy violations.

Linux monitoring may involve:

- User activity.
- Authentication events.
- Processes.
- Services.
- Network connections.
- System logs.

# 9. Why Day 01 Matters for a SOC Analyst

Day 01 establishes the knowledge required for later Linux investigations.

| Knowledge | Future SOC Application |
|---|---|
| Linux operating system | Understanding Linux-based systems |
| Kernel | Understanding system-level operations |
| Shell | Working with command-line tools |
| Users | Investigating account activity |
| Root privileges | Understanding administrative access |
| Processes | Identifying suspicious running programs |
| Distributions | Recognizing different Linux environments |
| Filesystem | Locating investigation evidence |
| Permissions | Investigating unauthorized access |

A SOC Analyst should not simply memorize Linux commands. They should understand what the operating system is doing and why a particular activity may be suspicious.

# 10. Important Revision Points

1. Linux is an open-source, Unix-like operating system built around the Linux kernel.
2. The kernel manages hardware and system resources.
3. A shell interprets commands entered by a user.
4. A terminal provides an interface for interacting with the shell.
5. CLI is text-based, while GUI is graphical.
6. A Linux distribution combines the kernel with utilities and other software.
7. Kali Linux is commonly used for security testing.
8. Ubuntu and Debian are general-purpose distributions.
9. RHEL is designed for enterprise environments.
10. Root can refer to the superuser account or the top-level filesystem directory.
11. A process is an instance of a running program.
12. Linux is important in SOC work because many servers, cloud systems and security tools use it.
13. Authentication verifies identity; authorization determines access.
14. Privilege escalation involves obtaining higher permissions.
15. Linux and Windows both require proper security monitoring.

# 11. Day 01 Knowledge Checklist

- [ ] Explain Linux in my own words.
- [ ] Explain what open source means.
- [ ] Describe the purpose of the Linux kernel.
- [ ] Explain the relationship between hardware, kernel, shell, applications and users.
- [ ] Differentiate between terminal and shell.
- [ ] Differentiate between CLI and GUI.
- [ ] Explain what a Linux distribution is.
- [ ] Identify Kali, Ubuntu, Debian and RHEL.
- [ ] Explain major differences between Linux and Windows.
- [ ] Define root user and root directory.
- [ ] Explain processes, filesystems and permissions.
- [ ] Describe why Linux knowledge is important for SOC Analysts.
- [ ] Explain authentication, authorization and privilege escalation.

# 12. Lesson Completion Summary

**Lesson:** Day 01 — Linux Fundamentals

**Main focus:** Linux introduction, architecture, distributions, operating-system comparison, terminology and SOC relevance.

**Learning outcome:** Established the foundational theoretical knowledge needed to understand and investigate Linux systems.

**Practical status:** This lesson's documented scope is foundational theory. No practical lab completion or command output is claimed in these notes.

---

**SOC Analyst Journey | Week 03 | Day 01**
