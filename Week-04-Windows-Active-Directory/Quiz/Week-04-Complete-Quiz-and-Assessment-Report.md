# Week 04 – Complete Knowledge Check Quiz
## Windows, Active Directory and Event Logs

**Purpose:** Additional knowledge-check questions based on the seven days of Week 04 study material.

**Total Questions:** 35  
**Questions per Day:** 5  
**Format:** Multiple Choice Questions (MCQs)

---

# Day 01 – Windows Fundamentals and Processes

### Q1. Which Windows directory contains essential operating-system files and executables?

A. C:\Users  
B. C:\Windows\System32  
C. C:\Temp  
D. C:\Downloads  

**Correct Answer: B — C:\Windows\System32**

### Q2. Which Windows process is responsible for managing the graphical desktop and taskbar?

A. lsass.exe  
B. services.exe  
C. explorer.exe  
D. smss.exe  

**Correct Answer: C — explorer.exe**

### Q3. Which command displays currently running processes in PowerShell?

A. Get-Process  
B. Get-Service  
C. Get-ComputerInfo  
D. Get-Location  

**Correct Answer: A — Get-Process**

### Q4. What does PID represent?

A. Process Installation Directory  
B. Parent Information Data  
C. Program Identification Document  
D. Process Identifier  

**Correct Answer: D — Process Identifier**

### Q5. Which Windows process normally runs with PID 4?

A. explorer.exe  
B. System  
C. services.exe  
D. winlogon.exe  

**Correct Answer: B — System**

---

# Day 02 – Windows Registry and Persistence

### Q6. What is the primary purpose of the Windows Registry?

A. Store only user documents  
B. Manage network cables  
C. Store Windows and application configuration settings  
D. Replace the Windows file system  

**Correct Answer: C — Store Windows and application configuration settings**

### Q7. Which Registry hive contains settings for the currently logged-in user?

A. HKEY_CURRENT_USER (HKCU)  
B. HKEY_LOCAL_MACHINE (HKLM)  
C. HKEY_CLASSES_ROOT (HKCR)  
D. HKEY_USERS (HKU)  

**Correct Answer: A — HKEY_CURRENT_USER (HKCU)**

### Q8. Which Registry location is commonly investigated for user-level startup persistence?

A. HKCU\ControlPanel  
B. HKLM\Hardware  
C. HKCU\Software\Microsoft\Windows\CurrentVersion\Run  
D. HKLM\BCD00000000  

**Correct Answer: C — HKCU\Software\Microsoft\Windows\CurrentVersion\Run**

### Q9. What is Registry persistence?

A. Deleting temporary files  
B. Using Registry settings to maintain execution or startup behavior  
C. Changing screen resolution  
D. Clearing the Recycle Bin  

**Correct Answer: B — Using Registry settings to maintain execution or startup behavior**

### Q10. Which tool provides a graphical interface for examining Registry keys?

A. Task Scheduler  
B. Event Viewer  
C. Disk Management  
D. Registry Editor (regedit)  

**Correct Answer: D — Registry Editor (regedit)**

---

# Day 03 – PowerShell for SOC Analysts

### Q11. Which command displays detailed information about the local computer?

A. Get-ComputerInfo  
B. Get-ChildItem  
C. Get-Content  
D. Get-History  

**Correct Answer: A — Get-ComputerInfo**

### Q12. Which PowerShell command retrieves Windows services?

A. Get-Process  
B. Get-Service  
C. Get-EventLog  
D. Get-NetAdapter  

**Correct Answer: B — Get-Service**

### Q13. What does the pipeline symbol | do in PowerShell?

A. Deletes a command  
B. Starts a new computer session  
C. Passes output from one command to another  
D. Closes PowerShell  

**Correct Answer: C — Passes output from one command to another**

### Q14. Which command retrieves Windows event records?

A. Get-Process  
B. Get-Item  
C. Get-Service  
D. Get-WinEvent  

**Correct Answer: D — Get-WinEvent**

### Q15. Which command can retrieve active TCP connections?

A. Get-NetTCPConnection  
B. Get-LocalUser  
C. Get-ComputerInfo  
D. Get-ChildItem  

**Correct Answer: A — Get-NetTCPConnection**

---

# Day 04 – Active Directory Fundamentals

### Q16. What is the main purpose of Active Directory Domain Services?

A. Edit images  
B. Centralize identity, authentication and resource management  
C. Monitor CPU temperature  
D. Manage browser bookmarks  

**Correct Answer: B — Centralize identity, authentication and resource management**

### Q17. What is a Domain Controller?

A. A computer that stores only temporary files  
B. A network printer  
C. A server that provides Active Directory domain services  
D. A Windows desktop theme  

**Correct Answer: C — A server that provides Active Directory domain services**

### Q18. What is a Group Policy Object (GPO) used for?

A. Applying centralized configuration and security policies  
B. Increasing monitor brightness  
C. Compressing files  
D. Creating browser extensions  

**Correct Answer: A — Applying centralized configuration and security policies**

### Q19. Which Active Directory object represents a computer joined to a domain?

A. Organizational Unit  
B. Security Policy  
C. DNS Cache  
D. Computer Account  

**Correct Answer: D — Computer Account**

### Q20. What is an Organizational Unit (OU)?

A. A type of network cable  
B. A container used to organize directory objects  
C. A Windows process  
D. A Registry value  

**Correct Answer: B — A container used to organize directory objects**

---

# Day 05 – Kerberos and NTLM Authentication

### Q21. Which authentication protocol is commonly used by Active Directory in domain environments?

A. FTP  
B. ICMP  
C. Kerberos  
D. DHCP  

**Correct Answer: C — Kerberos**

### Q22. What does TGT stand for?

A. Ticket-Granting Ticket  
B. Trusted Group Token  
C. Temporary Gateway Transfer  
D. Terminal Group Table  

**Correct Answer: A — Ticket-Granting Ticket**

### Q23. Which Kerberos service issues Ticket-Granting Tickets?

A. DNS Server  
B. DHCP Server  
C. File Server  
D. Key Distribution Center (KDC)  

**Correct Answer: D — Key Distribution Center (KDC)**

### Q24. Which Windows Security Event ID indicates NTLM credential validation?

A. 4624  
B. 4776  
C. 4688  
D. 4768  

**Correct Answer: B — 4776**

### Q25. What is one important security advantage of Kerberos over traditional NTLM authentication?

A. It eliminates all authentication risks  
B. It does not require identities  
C. It supports ticket-based authentication and mutual authentication  
D. It disables Windows logging  

**Correct Answer: C — It supports ticket-based authentication and mutual authentication**

---

# Day 06 – Windows Event Logs and Sysmon

### Q26. Which Event ID indicates a successful Windows logon?

A. 4624  
B. 4625  
C. 4688  
D. 4776  

**Correct Answer: A — 4624**

### Q27. Which Event ID indicates a failed Windows logon?

A. 4768  
B. 4625  
C. 4624  
D. 7045  

**Correct Answer: B — 4625**

### Q28. Which Sysmon Event ID records process creation?

A. Event ID 3  
B. Event ID 22  
C. Event ID 1  
D. Event ID 11  

**Correct Answer: C — Event ID 1**

### Q29. Which Sysmon Event ID records network connections?

A. Event ID 1  
B. Event ID 5  
C. Event ID 22  
D. Event ID 3  

**Correct Answer: D — Event ID 3**

### Q30. Which Sysmon Event ID records DNS queries?

A. Event ID 22  
B. Event ID 1  
C. Event ID 3  
D. Event ID 7  

**Correct Answer: A — Event ID 22**

---

# Day 07 – Windows SOC Investigation and Month 1 Review

### Q31. During a SOC investigation, what should an analyst do first when reviewing a suspicious process?

A. Immediately delete it  
B. Investigate its name, path, parent process and behavior  
C. Disable the entire operating system  
D. Ignore it  

**Correct Answer: B — Investigate its name, path, parent process and behavior**

### Q32. Why is timestamp correlation important during incident investigation?

A. It increases CPU speed  
B. It removes Registry keys  
C. It helps reconstruct the sequence of events  
D. It automatically blocks attackers  

**Correct Answer: C — It helps reconstruct the sequence of events**

### Q33. Which combination provides stronger evidence when investigating suspicious activity?

A. Only the computer wallpaper  
B. Only the username  
C. Only the process name  
D. Authentication logs, process activity, network connections and related evidence  

**Correct Answer: D — Authentication logs, process activity, network connections and related evidence**

### Q34. What should an analyst do when collecting digital evidence?

A. Preserve evidence and document collection details  
B. Modify original evidence unnecessarily  
C. Delete suspicious logs  
D. Ignore timestamps  

**Correct Answer: A — Preserve evidence and document collection details**

### Q35. What is the primary responsibility of a SOC analyst during an investigation?

A. Reinstall every computer  
B. Monitor, investigate, correlate and report security events  
C. Delete all network traffic  
D. Disable all user accounts  

**Correct Answer: B — Monitor, investigate, correlate and report security events**

---

# Answer Key

| Question | Answer | Question | Answer |
|---|---|---|---|
| 1 | B | 19 | D |
| 2 | C | 20 | B |
| 3 | A | 21 | C |
| 4 | D | 22 | A |
| 5 | B | 23 | D |
| 6 | C | 24 | B |
| 7 | A | 25 | C |
| 8 | C | 26 | A |
| 9 | B | 27 | B |
| 10 | D | 28 | C |
| 11 | A | 29 | D |
| 12 | B | 30 | A |
| 13 | C | 31 | B |
| 14 | D | 32 | C |
| 15 | A | 33 | D |
| 16 | B | 34 | A |
| 17 | C | 35 | B |
| 18 | A |  |  |

---

## Knowledge Check Completion

This quiz is an additional revision resource for Week 04. It does not replace or change the original seven daily assessment scores.

**Recommended use:** Attempt the questions without looking at the answer key, then review incorrect answers and revisit the corresponding daily notes.# Week 04 – Windows, Active Directory and Event Logs
## Assessment Report

### Overview
This report documents the results of the seven daily assessments completed during Week 04 of the SOC Analyst learning journey.

### Daily Assessment Results

| Day | Assessment Topic | Score | Percentage |
|---|---|---:|---:|
| Day 01 | Windows Fundamentals and Processes | 20/20 | 100% |
| Day 02 | Windows Registry and Persistence | 17/20 | 85% |
| Day 03 | PowerShell for SOC Analysts | 10/10 | 100% |
| Day 04 | Active Directory Fundamentals | 10/10 | 100% |
| Day 05 | Kerberos and NTLM Authentication | 10/10 | 100% |
| Day 06 | Windows Event Logs and Sysmon | 10/10 | 100% |
| Day 07 | Windows SOC Investigation and Month 1 Review | 10/10 | 100% |

### Overall Performance

- Total questions: 90
- Correct answers: 87
- Incorrect answers: 3
- Overall score: **87/90**
- Overall percentage: **96.67%**

### Registry Revision

After the Day 02 assessment, a separate revision exercise was completed.

- Revision score: 3/3
- Revision percentage: 100%

The revision result is recorded separately and is not added to the original assessment score.

### Learning Outcomes

The assessments evaluated knowledge of:

1. Windows operating-system fundamentals and processes.
2. Windows Registry and persistence locations.
3. PowerShell investigation commands.
4. Active Directory structure and administration.
5. Kerberos and NTLM authentication.
6. Windows Security logs and Sysmon event IDs.
7. Evidence correlation and SOC investigation methodology.

### Readiness Decision

**Assessment Status: Ready for Practical Investigation**

The learner demonstrated strong theoretical understanding across the seven Week 04 topics and is ready to continue hands-on Windows SOC investigations.

### Practical Environment Limitations

The current Windows 10 Pro workstation is joined to a workgroup rather than an Active Directory domain. Active Directory domain investigations require a separate lab environment.

Sysmon telemetry is also pending installation and configuration. Screenshots for unavailable telemetry must be added only after genuine events have been collected.

### Conclusion

Week 04 theoretical learning and assessments are complete. Practical documentation and environment configuration are being completed separately.
