<p align="center">
  <img src="screenshots/banner.png" width="100%">
</p>
<p align="center">

![Microsoft Sentinel](https://img.shields.io/badge/Microsoft%20Sentinel-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Microsoft Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![KQL](https://img.shields.io/badge/KQL-005571?style=for-the-badge)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![SIEM](https://img.shields.io/badge/SIEM-FF6F00?style=for-the-badge)
![Threat Hunting](https://img.shields.io/badge/Threat%20Hunting-8A2BE2?style=for-the-badge)

</p>
## Project Summary

- Built a Microsoft Sentinel SIEM lab in Azure
- Investigated Windows Event ID 4625 failed logons
- Used Kusto Query Language (KQL) to analyze authentication events
- Identified suspicious source IP addresses
- Practiced SOC analyst investigation workflows
# Microsoft Sentinel SOC Lab

## Project Overview

This project demonstrates how Microsoft Sentinel can be used as a Security Information and Event Management (SIEM) platform to detect and investigate Windows authentication failures.

Using Azure Virtual Machines and Microsoft Sentinel, I collected Windows Security Event Logs, analyzed failed logon attempts (Event ID 4625), identified suspicious IP addresses, and investigated authentication activity using Kusto Query Language (KQL).
![Microsoft Sentinel Overview](screenshots/01-microsoft-sentinel-overview.png)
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

![Failed Logons Event ID 4625](screenshots/03-eventID-4625-failed-logons.png)

---

### 2. Failed Logons by IP Address

- Counted failed logons by source IP
- Identified suspicious external IP addresses
- Prioritized the highest-volume attack source

![Failed Logons by IP](screenshots/05-Failed-Logons-by-IP.png)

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

![Suspicious IP Investigation](screenshots/04-suspicious-IP-investigation.png)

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

