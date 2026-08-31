# SOC Investigation - Windows Brute-Force Detection

## 1. Investigation Overview

This document describes the investigation process followed after Splunk
generates a Windows Brute-Force Detection alert.

The purpose is to determine whether repeated failed authentication
attempts are legitimate activity or potentially malicious activity.

---

## 2. Investigation Objectives

The investigation aims to:

- Identify the targeted account
- Identify the source address
- Determine the number of failed attempts
- Determine the time period of activity
- Review authentication details
- Check for successful authentication
- Build an event timeline
- Determine whether the activity is suspicious
- Document the findings

---

# 3. Investigation Procedure

## Step 1 - Search Failed Logons

Use:

index=main EventCode=4625

This search displays Windows failed authentication events.

---

## Step 2 - Count Failed Attempts

Use:

index=main EventCode=4625
| stats count

This determines the total number of failed authentication events.

---

## Step 3 - Identify Target Accounts

Use:

index=main EventCode=4625
| stats count by Account_Name
| sort - count

This identifies accounts with the highest number of failed attempts.

---

## Step 4 - Identify Source Addresses

Use:

index=main EventCode=4625
| stats count by Source_Network_Address
| sort - count

This identifies sources associated with failed authentication attempts.

---

## Step 5 - Analyze Account and Source

Use:

index=main EventCode=4625
| stats count as failed_attempts by Account_Name, Source_Network_Address
| sort - failed_attempts

This helps identify repeated attempts against an account from a source.

---

## Step 6 - Apply Detection Threshold

Use:

index=main EventCode=4625
| stats count as failed_attempts by Account_Name, Source_Network_Address
| where failed_attempts >= 5
| sort - failed_attempts

Five or more failed attempts are treated as a potential suspicious
pattern for this project.

---

## Step 7 - Review Logon Type

Open the relevant Event ID 4625 event in Windows Event Viewer.

Review:

Logon Type

The Logon Type provides additional information about how the authentication
attempt occurred.

---

## Step 8 - Review Failure Information

Review:

Failure Reason
Status
Sub Status

These fields provide additional information about the authentication
failure.

---

# 4. Successful Login Investigation

Search for successful logons:

index=main EventCode=4624

Then:

index=main EventCode=4624
| stats count by Account_Name, Source_Network_Address

This helps determine whether a successful authentication occurred around
the suspicious activity.

---

# 5. Failed-to-Successful Pattern

Example:

4625
4625
4625
4625
4625
   ↓
4624

Multiple failed logons followed by a successful logon should receive
additional investigation.

However, this pattern alone does not prove that an account was compromised.

---

# 6. Timeline Investigation

Use:

index=main (EventCode=4624 OR EventCode=4625)

Review the events around the alert time.

Example:

10:10:01 - Event 4625 - Failed Logon
10:10:05 - Event 4625 - Failed Logon
10:10:08 - Event 4625 - Failed Logon
10:10:12 - Event 4625 - Failed Logon
10:10:15 - Event 4625 - Failed Logon
10:10:20 - Event 4624 - Successful Logon

Replace the example with actual events from the lab.

---

# 7. Risk Assessment

1-4 failed attempts:
Low

5-9 failed attempts:
Medium

10-19 failed attempts:
High

20+ failed attempts:
Critical

These thresholds are created specifically for this educational project.

---

# 8. False Positive Analysis

Repeated failed logons may have legitimate causes.

Examples:

- User entered the wrong password.
- User forgot the password.
- Application is using an old password.
- Scheduled task has outdated credentials.
- Authorized administrator activity.

Therefore, every alert should be investigated before declaring it malicious.

---

# 9. Potential True Positive Indicators

Activity becomes more suspicious when multiple indicators occur together.

Examples:

- Large number of failed attempts
- Very short time interval
- Same source repeatedly targeting an account
- Unexpected source address
- Suspicious account
- Failed attempts followed by successful authentication
- Activity outside normal behavior

---

# 10. Investigation Record

Incident ID:
INC-001

Alert Name:
Windows Brute Force Detection

Detection Time:
[Fill]

Target Account:
[Fill]

Source Address:
[Fill]

Failed Attempts:
[Fill]

Successful Login Observed:
[Yes / No]

Logon Type:
[Fill]

Failure Reason:
[Fill]

Risk Score:
[Fill]

Severity:
[Fill]

Final Classification:

[False Positive / Potential True Positive]

Investigator Notes:
[Fill]

---

# 11. Recommended Response

1. Verify whether the source is authorized.
2. Verify the activity with the account owner when appropriate.
3. Review successful authentication events.
4. Review surrounding Windows Security events.
5. Continue monitoring the account and source.
6. Follow authorized containment procedures if malicious activity is
   confirmed.
7. Document the investigation.

---

# 12. Investigation Conclusion

The final classification must be based on the actual evidence collected
during the investigation.

Possible outcomes:

False Positive

Potential True Positive

Confirmed Security Incident