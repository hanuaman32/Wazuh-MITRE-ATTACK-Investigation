
# Privileged Logon Investigation Using Wazuh and MITRE ATT&CK

## Project Overview
In this project, I investigated privileged logon alerts detected by Wazuh to identify whether the activity was malicious or normal administrative activity.

## Tools Used
- Wazuh SIEM
- MITRE ATT&CK Framework
- Windows Event Viewer
- Windows PowerShell

## Investigation Process
1. Analyzed the MITRE ATT&CK dashboard.
2. Identified and filtered privileged logon alerts.
3. Investigated Windows Event ID 4672.
4. Identified the related successful login using Event ID 4624.
5. Correlated both events using the Logon ID.
6. Analyzed the source IP, logon type, and assigned privileges.
7. Cross-verified logs using Windows Event Viewer and PowerShell.
8. Checked for possible brute force activity using Event ID 4625.

## Key Findings
- Both events belonged to the same login session.
- The recorded source IP was localhost.
- The logon type was interactive.
- No matching failed login alerts were found.
- No evidence of malicious privilege escalation was identified.

## Final Verdict
Based on the available evidence, the activity was classified as Likely Benign Administrative Activity, pending final authorization verification.

## Skills Gained
- Alert Triage
- Threat Hunting
- MITRE ATT&CK Analysis
- Windows Security Log Analysis
- Event Correlation
- Incident Classification

## Project Documentation
[View Complete Investigation Report](./Privileged_Logon_Investigation_GitHub_Redacted.pdf)

## Data Privacy
Sensitive endpoint identifiers have been redacted from the report before public sharing.
