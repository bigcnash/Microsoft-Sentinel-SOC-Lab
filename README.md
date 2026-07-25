# Microsoft Sentinel SOC Lab

## Project Overview

This project demonstrates how Microsoft Sentinel can be used as a Security Information and Event Management (SIEM) platform to detect and investigate Windows authentication failures.

Using Azure Virtual Machines and Microsoft Sentinel, I collected Windows Security Event Logs, analyzed failed logon attempts (Event ID 4625), identified suspicious IP addresses, and investigated authentication activity using Kusto Query Language (KQL).
![Microsoft Sentinel Overview](screenshots/01-Microsoft-Sentinel-Overview.png)
---

## Lab Environment

- Microsoft Sentinel
- Azure Virtual Machine (Windows)
- Log Analytics Workspace
- Windows Security Event Logs
- Kusto Query Language (KQL)

---

## Investigations Performed

### 1. Failed Logon Events (Event ID 4625)

- Queried Windows Security Event Logs
- Filtered Event ID 4625
- Reviewed authentication failures
- Examined usernames, computers, failure reasons, and logon types

![Event ID 4625 Failed Logons](screenshots/03-eventid-4625-failed-logons.png)

---

### 2. Failed Logons by IP Address

- Counted failed logons by source IP
- Identified suspicious external IP addresses
- Prioritized the highest-volume attack source

![Failed Logons by IP Address](screenshots/05-failed-logons-by-ip.png)

---

### 3. Suspicious IP Investigation

Investigated the IP address responsible for the highest number of failed authentication attempts.

Collected:

- Username
- Computer Name
- Failure Reason
- Logon Type
- Source IP Address
- Timestamp

![Suspicious IP Investigation](screenshots/04-suspicious-ip-investigation.png)

---

## Skills Demonstrated

- Microsoft Sentinel
- Azure Virtual Machines
- Windows Event Logs
- Kusto Query Language (KQL)
- Log Analysis
- Threat Hunting
- Security Investigation

## Conclusion

This project demonstrates how Microsoft Sentinel and Kusto Query Language (KQL) can be used to investigate Windows authentication events, identify suspicious IP addresses, and perform SOC analyst workflows. It showcases hands-on experience with Microsoft Azure, SIEM operations, log analysis, threat hunting, and security investigations.

