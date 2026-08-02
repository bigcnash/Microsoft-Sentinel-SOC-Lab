<p align="center">
  <img src="screenshots/banner.png" width="100%">
</p>

# Microsoft Sentinel SOC Incident Response Lab

## Project Summary

This project simulates the end-to-end workflow of a Tier 1 SOC Analyst investigating a suspected brute-force attack.

Microsoft Sentinel was used as the SIEM to detect repeated Windows Event ID 4625 failed authentication attempts. KQL and Advanced Hunting were then used to investigate the activity, identify the affected account and source IP address, analyze the attack pattern, and collect supporting evidence.

The investigation followed a structured SOC triage methodology:

**Alert → Triage → Who → What → When → Where → How → Evidence → Verdict → Recommended Action**

The incident was then documented and managed in **TheHive**, where investigation tasks were completed, evidence was recorded, a True Positive verdict was established, remediation actions were recommended, and the case was closed.

## Technologies Used

- Microsoft Azure
- Microsoft Sentinel
- Microsoft Defender
- Log Analytics
- Kusto Query Language (KQL)
- Windows Security Event Logs
- Windows Event ID 4625
- TheHive
- Linux
- VirtualBox
- Incident Response / Case Management

## Scenario

A Microsoft Sentinel analytics rule detected repeated failed authentication attempts against a Windows system. The alert indicated potential brute-force activity and generated a security incident requiring analyst investigation.

As the SOC analyst, the objective was to determine:

- **Who** was targeted?
- **What** security event occurred?
- **When** did the activity occur?
- **Where** did the activity originate?
- **How** was the attack performed?

- ## SOC Investigation & Triage

### 1. Alert Detection

Microsoft Sentinel generated an incident after detecting repeated Windows authentication failures on the monitored endpoint.

The incident was classified as **Medium severity** and required investigation to determine whether the activity represented legitimate user error or a potential brute-force attack.

### 2. Initial Incident Review

The Sentinel incident was opened and reviewed to establish the initial scope of the activity. The alert provided the starting point for the investigation and confirmed repeated failed logon activity associated with the monitored Windows system.

### Sentinel Incident Detection

Microsoft Sentinel generated the **Repeated Failed Logon Attempts – SOC-VM01** incident after detecting suspicious authentication activity.

![Microsoft Sentinel Incident Detection](screenshots/01-sentinel-incident-list.png)

### 3. Evidence Collection

The alert evidence identified:

- **Account:** Administrator
- **Computer:** SOC-VM01
- **Windows Event ID:** 4625
- **Failed Attempts:** 21
- **Source IP:** 91.109.113.43

Windows Event ID 4625 represents a failed account logon and was used as the primary authentication event for the investigation.
- **What evidence** supports the findings?
- **What is the analyst verdict?**
- **What remediation actions should be recommended?**
