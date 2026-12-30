# Week 03 — Linux Fundamentals: Complete Quiz and Assessment Report

## Section 1 — Linux Fundamentals

**Q1. What is Linux?**

**Answer:** An open-source operating system kernel.

**Q2. Which command displays the currently logged-in username?**

**Answer:** `whoami`

**Q3. Which command displays detailed information about the Linux kernel?**

**Answer:** `uname -a`

**Q4. Which command displays the current working directory?**

**Answer:** `pwd`

**Q5. Which directory is the root of the Linux filesystem?**

**Answer:** `/`

## Section 2 — Linux Commands and Navigation

**Q6. Which command lists files and directories?**

**Answer:** `ls`

**Q7. Which command displays hidden files?**

**Answer:** `ls -a`

**Q8. Which command changes the current directory?**

**Answer:** `cd`

**Q9. Which command creates a new directory?**

**Answer:** `mkdir`

**Q10. Which command creates an empty file?**

**Answer:** `touch`

**Q11. Which command displays the contents of a text file?**

**Answer:** `cat`

**Q12. Which command displays the first lines of a file?**

**Answer:** `head`

**Q13. Which command displays the last lines of a file?**

**Answer:** `tail`

**Q14. Which command searches for matching text inside files?**

**Answer:** `grep`

## Section 3 — Files, Users and Permissions

**Q15. Which command displays file permissions and ownership?**

**Answer:** `ls -l`

**Q16. What does the permission value 755 represent?**

**Answer:** Owner: read, write, execute; Group: read and execute; Others: read and execute.

**Q17. Which command changes file permissions?**

**Answer:** `chmod`

**Q18. Which command changes file ownership?**

**Answer:** `chown`

**Q19. Which file stores local Linux user account information?**

**Answer:** `/etc/passwd`

**Q20. Which file stores Linux group information?**

**Answer:** `/etc/group`

**Q21. Which command displays a user's identity and group IDs?**

**Answer:** `id`

**Q22. What does sudo allow a permitted user to do?**

**Answer:** Execute commands with elevated privileges.

## Section 4 — Processes and Services

**Q23. Which command displays running processes?**

**Answer:** `ps`

**Q24. Which command displays processes in a continuously updating interface?**

**Answer:** `top`

**Q25. What does PID stand for?**

**Answer:** Process ID.

**Q26. Which command searches for processes by name?**

**Answer:** `pgrep`

**Q27. Which command terminates a process using its PID?**

**Answer:** `kill`

**Q28. Which command manages systemd services?**

**Answer:** `systemctl`

**Q29. Which command checks the status of the SSH service?**

**Answer:** `systemctl status ssh`

## Section 5 — Network and Port Investigation

**Q30. Which command displays Linux network interfaces and IP addresses?**

**Answer:** `ip addr`

**Q31. Which command displays the routing table?**

**Answer:** `ip route`

**Q32. Which command displays listening TCP and UDP ports?**

**Answer:** `ss -tuln`

**Q33. What does a listening port indicate?**

**Answer:** A service is waiting for incoming network connections on that port.

**Q34. Which command displays network interface information in a brief format?**

**Answer:** `ip -br addr`

**Q35. What does SSH stand for?**

**Answer:** Secure Shell.

## Section 6 — Linux Logs and Authentication Investigation

**Q36. Where are most traditional Linux system log files stored?**

**Answer:** `/var/log/`

**Q37. Which command displays system journal logs?**

**Answer:** `journalctl`

**Q38. Which command searches for SSH-related log entries?**

**Answer:** `grep -i sshd`

**Q39. What does a failed password entry indicate?**

**Answer:** An unsuccessful authentication attempt.

**Q40. Which command displays previous login sessions?**

**Answer:** `last`

**Q41. Why should a SOC Analyst investigate repeated failed login attempts?**

**Answer:** They may indicate brute-force activity or unauthorized access attempts.

**Q42. Which command filters journal entries by priority level?**

**Answer:** `journalctl -p`

## Section 7 — Cron, Bash and Automation

**Q43. What is Cron used for in Linux?**

**Answer:** Scheduling commands and scripts to run automatically.

**Q44. Which command displays the current user's Cron jobs?**

**Answer:** `crontab -l`

**Q45. Which file contains the system-wide Cron configuration?**

**Answer:** `/etc/crontab`

**Q46. Which command makes a script executable?**

**Answer:** `chmod +x`

**Q47. What is a Bash script?**

**Answer:** A file containing commands executed by the Bash shell.

**Q48. What is the purpose of an if statement in Bash?**

**Answer:** To execute commands based on a condition.

**Q49. What is the purpose of a loop in Bash?**

**Answer:** To repeat commands.

**Q50. Why is automation useful in SOC operations?**

**Answer:** It reduces repetitive manual work and helps perform monitoring tasks consistently.

---

# Section 8 — Final Linux SOC Assessment

**Q51. Which command identifies the current Linux user?**

**Answer:** `whoami`

**Q52. Which command provides detailed user and group identity information?**

**Answer:** `id`

**Q53. Which Linux file contains local account information?**

**Answer:** `/etc/passwd`

**Q54. Which command changes file permissions?**

**Answer:** `chmod`

**Q55. What does the execute permission allow?**

**Answer:** It allows a file to be executed as a program or script, subject to other access conditions.

**Q56. Which command displays running processes with detailed information?**

**Answer:** `ps aux`

**Q57. Which command checks whether a systemd service is running?**

**Answer:** `systemctl status service_name`

**Q58. Which command displays listening network sockets?**

**Answer:** `ss -tuln`

**Q59. Which protocol provides secure remote command-line access?**

**Answer:** SSH.

**Q60. Which Linux command displays the routing table?**

**Answer:** `ip route`

**Q61. Which command is used to inspect system journal entries?**

**Answer:** `journalctl`

**Q62. What does repeated failed SSH authentication activity potentially indicate?**

**Answer:** A brute-force attack or unauthorized login attempts.

**Q63. What is the purpose of `/var/log/`?**

**Answer:** It stores system and application log files.

**Q64. Which command displays previous login records?**

**Answer:** `last`

**Q65. What is the purpose of Cron?**

**Answer:** To schedule automatic execution of commands and scripts.

**Q66. Why should a SOC Analyst investigate unexpected Cron jobs?**

**Answer:** They may be used for unauthorized persistence or suspicious scheduled execution.

**Q67. Which command gives a script executable permission?**

**Answer:** `chmod +x script.sh`

**Q68. What is the purpose of Bash conditions?**

**Answer:** To control script execution according to specified conditions.

**Q69. What is the purpose of Bash loops?**

**Answer:** To repeat a set of commands automatically.

**Q70. What is the main benefit of Bash automation for a SOC Analyst?**

**Answer:** Automating repetitive investigation and monitoring tasks.

---

## Final Assessment Record

| Field | Result |
|---|---|
| Original Final Assessment Questions | 20 |
| Correct Answers | 20 |
| Incorrect Answers | 0 |
| Final Score | 20/20 |
| Percentage | 100% |
| Result | Passed |

**Note:** Questions 51–70 are a general revision set, not a verbatim reproduction of the original 20-question assessment. The confirmed original assessment result was 20/20 (100%).
