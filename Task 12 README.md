# Task 12: Log Monitoring & Analysis

## 🚩 Project Overview
This task focused on the detection of security incidents through manual log analysis. Using native CLI tools on Linux and GUI tools on Windows, I learned to filter raw log data to identify **Indicators of Compromise (IOCs)** such as repeated authentication failures (Brute Force attacks).

## 🛠️ Tools Used
* **Linux CLI:** `grep`, `awk`, `cat` (for parsing text logs).
* **Windows:** Event Viewer (for structured log analysis).
* **Log Source:** `/var/log/auth.log` and Windows Security Log.

## 🔍 Methodology
The analysis followed the standard Incident Response detection phase:
1.  **Collection:** Accessed the raw log repositories on the target systems.
2.  **Filtering:** Used specific filters to remove "noise" (successful logins):
    * *Linux:* `grep "Failed password"`
    * *Windows:* Event ID `4625`
3.  **Correlation:** Grouped the failed events by "Source IP" to identify if multiple failures came from a single attacker.
4.  **Reporting:** Documented the timestamps, attacker IPs, and targeted usernames.

## 💻 Commands Executed
### Linux Log Analysis
```bash
# Search for failed SSH logins
grep "Failed password" /var/log/auth.log

# Count failures by IP Address (The "SIEM" Logic)
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr