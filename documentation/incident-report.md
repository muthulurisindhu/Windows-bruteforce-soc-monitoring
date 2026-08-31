
# INCIDENT REPORT

## Windows Brute-Force Detection & SOC Monitoring

---

# 1. Incident Information

Incident ID:
INC-001

Incident Name:
Windows Brute-Force Detection

Detection Tool:
Splunk Enterprise

Log Source:
Windows Security Event Logs

Primary Event:
4625 - Failed Logon

Related Event:
4624 - Successful Logon

Detection Method:
SPL-based Detection

Status:
[Investigating / Escalated / Closed]

Severity:
[Low / Medium / High / Critical]

---

# 2. Detection Summary

Splunk detected repeated failed authentication attempts against a
Windows account.

The activity exceeded the configured threshold of five or more failed
authentication attempts.

The activity was therefore identified as a potential brute-force pattern
and was selected for SOC investigation.

---

# 3. Incident Details

Detection Date and Time:
[Fill]

Target Account:
[Fill]

Source Address:
[Fill]

Failed Authentication Attempts:
[Fill]

Successful Authentication:
[Yes / No]

Logon Type:
[Fill]

Failure Reason:
[Fill]

---

# 4. Detection Query

index=main EventCode=4625
| stats count as failed_attempts by Account_Name, Source_Network_Address
| where failed_attempts >= 5
| sort - failed_attempts

---

# 5. Risk Assessment

1-4 failed attempts:
Risk Score: 10
Severity: Low

5-9 failed attempts:
Risk Score: 40
Severity: Medium

10-19 failed attempts:
Risk Score: 70
Severity: High

20+ failed attempts:
Risk Score: 90
Severity: Critical

Observed Risk Score:
[Fill]

Observed Severity:
[Fill]

Note:
This is a project-specific educational risk model and is not a universal
industry standard.

---

# 6. Investigation Findings

## Finding 1 - Authentication Failures

Multiple Event ID 4625 events were detected.

---

## Finding 2 - Target Account

Target Account:

[Fill]

---

## Finding 3 - Source Address

Source Address:

[Fill]

---

## Finding 4 - Attempt Count

Failed Attempts:

[Fill]

---

## Finding 5 - Successful Authentication

Was a successful authentication observed?

[Yes / No]

---

## Finding 6 - Timeline

Activity Start Time:

[Fill]

Activity End Time:

[Fill]

---

# 7. Event Timeline

Time:
[Fill]

Event ID:
4625

Account:
[Fill]

Source:
[Fill]

Description:
Failed Logon


Time:
[Fill]

Event ID:
4625

Account:
[Fill]

Source:
[Fill]

Description:
Failed Logon


Time:
[Fill]

Event ID:
4625

Account:
[Fill]

Source:
[Fill]

Description:
Failed Logon


Time:
[Fill]

Event ID:
4625

Account:
[Fill]

Source:
[Fill]

Description:
Failed Logon


Time:
[Fill]

Event ID:
4625

Account:
[Fill]

Source:
[Fill]

Description:
Failed Logon


Time:
[Fill]

Event ID:
4624

Account:
[Fill]

Source:
[Fill]

Description:
Successful Logon

Replace these example entries with actual events from your Splunk
investigation.

---

# 8. Root Cause Analysis

Initial Assessment:

The alert was triggered by repeated failed authentication attempts.

Possible causes include:

- Incorrect password
- User error
- Application using outdated credentials
- Authorized administrative activity
- Password guessing
- Brute-force activity

Root Cause:

[Fill after completing the investigation]

Do not assume malicious activity without supporting evidence.

---

# 9. Impact Assessment

Affected Account:

[Fill]

Affected System:

[Fill]

Confirmed Unauthorized Access:

[Yes / No / Unknown]

Confirmed Account Compromise:

[Yes / No / Unknown]

Business Impact:

[Fill]

---

# 10. Response Actions

The following investigation actions were performed:

1. Reviewed Event ID 4625.
2. Reviewed Event ID 4624.
3. Identified the target account.
4. Identified the source address.
5. Reviewed authentication timing.
6. Reviewed Logon Type.
7. Reviewed Failure Reason.
8. Calculated the project risk score.
9. Reviewed the Splunk alert.
10. Documented the investigation.

Additional Actions:

[Fill if applicable]

---

# 11. Recommended Actions

1. Verify whether the source address is authorized.
2. Validate the activity with the account owner when appropriate.
3. Review successful authentication events.
4. Review surrounding Windows Security events.
5. Continue monitoring the affected account.
6. Continue monitoring the source address.
7. Follow authorized containment procedures if malicious activity is
   confirmed.
8. Document the final classification.

---

# 12. Final Classification

Select one:

[ ] False Positive

[ ] Potential True Positive

[ ] Confirmed Security Incident

Reason:

[Explain the evidence supporting the classification.]

---

# 13. Final Status

Select one:

[ ] Investigating

[ ] Escalated

[ ] Closed

---

# 14. Lessons Learned

This project demonstrates how Splunk can be used to monitor Windows
authentication events and detect repeated failed logons.

The investigation demonstrates the importance of analyzing both failed
and successful authentication events and reviewing the complete timeline.

Future improvements could include:

- Additional Windows Event IDs
- Advanced event correlation
- Threat intelligence enrichment
- Automated response
- Additional dashboards
- Anomaly detection

---

# 15. Evidence

The following evidence should be added to the project:

1. Windows Event Viewer - Event ID 4625
2. Windows Event Viewer - Event ID 4624
3. Splunk Security Events
4. SPL Detection Query
5. Detection Results
6. Risk Score
7. Splunk Dashboard
8. Splunk Alert
9. Investigation Timeline
10. Final Incident Report

Store screenshots in:

screenshots/

---

# 16. Conclusion

The Windows Brute-Force Detection & SOC Monitoring project demonstrates
a complete beginner SOC workflow using Splunk Enterprise and native
Windows Security Event Logs.

The project detects repeated authentication failures, identifies the
affected account and source, generates an alert, supports investigation,
and documents the incident.

The project is implemented without Universal Forwarder and without Sysmon.

---

# 17. Disclaimer

This incident report is intended for an authorized cybersecurity lab and
educational portfolio project.

Testing should only be performed on systems and accounts for which
permission has been granted.