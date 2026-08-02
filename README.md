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

![Microsoft Sentinel Incident Detection](screenshots/01-sentinel-incident-alert.png)

### Incident Details and Initial Scope

The Sentinel incident was reviewed to establish the initial scope of the alert, including severity, detection activity, timestamps, and associated security events.

![Sentinel Incident Details](screenshots/02-sentinel-incident-details.png)

### 3. Evidence Collection

The alert evidence identified:

- **Account:** Administrator
- **Computer:** SOC-VM01
- **Windows Event ID:** 4625
- **Failed Attempts:** 21
- **Source IP:** 91.109.113.43

  ### Failed Logon Evidence

The Sentinel alert identified **21 failed authentication attempts** against the Administrator account on SOC-VM01. This provided the core evidence used to investigate the suspected brute-force activity.

![Failed Logon Summary](screenshots/03-sentinel-failed-logon-summary.png)

Windows Event ID 4625 represents a failed account logon and was used as the primary authentication event for the investigation.
- **What evidence** supports the findings?
- **What is the analyst verdict?**
- **What remediation actions should be recommended?**

 ### KQL Event Analysis

Kusto Query Language (KQL) was used to query Windows SecurityEvent data and analyze the authentication failures. The results helped identify the affected account, endpoint, source IP address, and frequency of failed logon attempts.

![KQL Event Analysis](screenshots/04-sentinel-kql-event-analysis.png)

### KQL Failed Logon Summary

The authentication events were summarized with KQL to group repeated failures by source IP, account, and computer. The analysis confirmed **21 failed logon attempts** associated with the suspicious source.

![KQL Failed Logon Summary](screenshots/05-sentinel-kql-failed-logon-summary.png)

### Event ID 4625 Validation

Windows Security Event ID **4625** was validated as the failed-logon event driving the investigation. Reviewing the underlying events confirmed the repeated authentication failures and strengthened the evidence supporting the incident.

![Event ID 4625 Validation](screenshots/06-sentinel-eventid-4625-validation.png)

### SOC Analyst Triage Summary

The investigation findings were documented using a structured SOC triage methodology:

- **Who:** Administrator account
- **What:** 21 failed Windows authentication attempts
- **When:** Activity occurred during the Sentinel detection window
- **Where:** SOC-VM01
- **How:** Repeated network logon failures from the identified source IP
- **Evidence:** Event ID 4625 logs, Microsoft Sentinel alert data, and KQL investigation results
- **Verdict:** Suspicious authentication activity requiring investigation
- **Recommended Action:** Monitor the source IP and Administrator account and escalate if successful authentication or continued attempts are detected

![SOC Analyst Triage Summary](screenshots/07-sentinel-soc-triage-summary.png)

## 4. Incident Response with TheHive

Following the Sentinel investigation, the findings were transferred into **TheHive** to demonstrate structured SOC case management and incident-response documentation.

A dedicated case was created for the suspected brute-force activity, allowing the investigation to progress from SIEM detection and triage into a formal incident-response workflow.

![TheHive Incident Response Platform](screenshots/08-thehive-incident-response-platform.png)

### Structured Incident Response Tasks

TheHive was used to organize the investigation into four SOC analyst tasks:

1. **Initial Alert Triage**
2. **Identify Who, What, When, and Where**
3. **Analyze Evidence and Determine How**
4. **Document Verdict and Recommended Action**

This created a repeatable incident-response workflow and ensured the investigation progressed from initial detection through final disposition.

![TheHive Incident Response Tasks](screenshots/09-thehive-incident-response-tasks.png)

### True Positive Verdict and Recommended Action

After reviewing the authentication evidence, the incident was classified as a **True Positive**.

The investigation confirmed repeated failed authentication attempts consistent with brute-force activity. The recommended response actions were to **block the suspicious source IP** and **reset the affected user's password**.

![TheHive True Positive Case Summary](screenshots/10-thehive-true-positive-case-summary.png)

### Incident Closure

The incident-response workflow was completed in TheHive after the investigation tasks, evidence review, analyst verdict, and recommended actions were documented.

The final case was closed as a **True Positive**, demonstrating the complete SOC incident lifecycle from initial Sentinel detection through investigation and case closure.

![TheHive Closed Incident Workflow](screenshots/11-thehive-closed-incident-workflow.png)

## Skills Demonstrated

- Microsoft Sentinel SIEM
- Kusto Query Language (KQL)
- Security alert triage
- Windows Event ID 4625 analysis
- Log analysis and evidence validation
- Incident investigation
- Who / What / When / Where / How analysis
- True Positive / False Positive determination
- Incident response and remediation recommendations
- TheHive case management
- SOC investigation documentation
- Linux administration
- Docker and Docker Compose
- Elasticsearch and Cassandra
- Security platform troubleshooting

## Conclusion

This project demonstrates an end-to-end Tier 1 SOC analyst workflow rather than simply generating security alerts.

A suspected brute-force attack was detected in Microsoft Sentinel, investigated using KQL and Windows Security logs, documented through a structured triage process, and transferred into TheHive for incident-response case management.

The investigation progressed from detection through evidence analysis, analyst verdict, remediation recommendations, and final case closure as a True Positive.

The lab demonstrates practical experience with the core SOC process:

**Detect → Triage → Investigate → Validate Evidence → Determine Verdict → Recommend Action → Document → Close**
