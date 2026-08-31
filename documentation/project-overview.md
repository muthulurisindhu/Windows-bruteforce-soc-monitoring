
# Windows Brute-Force Detection & SOC Monitoring Using Splunk

## 1. Project Overview

This project implements a beginner-level Security Operations Center (SOC)
monitoring and detection solution using Splunk Enterprise and native
Windows Security Event Logs.

The project focuses on identifying repeated failed authentication attempts
that may indicate password-guessing or brute-force activity.

Windows Security logs are collected locally by Splunk Enterprise without
using Universal Forwarder or Sysmon.

The collected events are searched and analyzed using Splunk Search
Processing Language (SPL).

Detection rules are created to identify suspicious authentication patterns.
The results are displayed through a SOC dashboard and Splunk alerts.

---

## 2. Main Goal

The main goal of this project is to detect repeated failed Windows
authentication attempts and identify potential brute-force activity using
Splunk.

The project demonstrates a basic SOC workflow:

Log Collection
      ↓
Detection
      ↓
Alert
      ↓
Investigation
      ↓
Incident Report

---

## 3. Objectives

The main objectives of this project are:

1. Monitor Windows Security Event Logs.
2. Identify successful and failed authentication events.
3. Monitor Event ID 4624 and Event ID 4625.
4. Detect repeated failed authentication attempts.
5. Identify the affected user account.
6. Identify the source network address.
7. Analyze failed login activity over time.
8. Create a simple risk-scoring mechanism.
9. Generate a Splunk alert.
10. Create a SOC monitoring dashboard.
11. Investigate detected activity.
12. Prepare an incident report.

---

## 4. Problem Statement

Windows systems generate many authentication events every day.

Manually checking these events in Windows Event Viewer can be difficult
for a SOC analyst.

Repeated failed login attempts may indicate:

- Incorrect passwords
- User mistakes
- Application authentication problems
- Password guessing
- Brute-force activity

Therefore, this project uses Splunk to centralize and analyze Windows
authentication events.

---

## 5. Scope

This project focuses on Windows authentication monitoring.

The primary events analyzed are:

Event ID 4624 - Successful Logon

Event ID 4625 - Failed Logon

The main detection focuses on repeated Event ID 4625 events.

---

## 6. Tools Used

Windows 10/11
Splunk Enterprise
Windows Event Viewer
Splunk Search Processing Language (SPL)
Splunk Dashboard
Splunk Alerts

---

## 7. Technologies Not Used

Universal Forwarder

Sysmon

EDR

SOAR

This project intentionally uses native Windows Security Event Logs and
Splunk Enterprise without Universal Forwarder and Sysmon.

---

## 8. Important Windows Event IDs

### Event ID 4624

Represents a successful Windows logon.

It is useful for checking whether a successful authentication occurred
around suspicious failed login activity.

### Event ID 4625

Represents a failed Windows logon.

Repeated 4625 events can be investigated as a possible indication of
password-guessing or brute-force activity.

---

## 9. Project Architecture

Windows System
      ↓
Windows Security Event Logs
      ↓
Splunk Enterprise
      ↓
SPL Queries
      ↓
Brute-Force Detection
      ↓
Risk Scoring
      ↓
Splunk Alert
      ↓
SOC Dashboard
      ↓
Investigation
      ↓
Incident Report

---

## 10. Detection Logic

The project uses repeated failed authentication attempts as the primary
detection condition.

Example detection query:

index=main EventCode=4625
| stats count as failed_attempts by Account_Name, Source_Network_Address
| where failed_attempts >= 5
| sort - failed_attempts

This query:

1. Searches for Event ID 4625.
2. Counts failed authentication attempts.
3. Groups events by account and source address.
4. Identifies accounts with five or more failures.
5. Sorts the suspicious activity.

---

## 11. Risk Scoring

The following scoring model is used for this educational project:

1-4 failed attempts:
Risk Score: 10
Severity: Low

5-9 failed attempts:
Risk Score: 40
Severity: Medium

10-19 failed attempts:
Risk Score: 70
Severity: High

20 or more failed attempts:
Risk Score: 90
Severity: Critical

These values are project-specific and are not universal industry
standards.

---

## 12. Dashboard

The Splunk dashboard can contain:

- Total Failed Logins
- Total Successful Logins
- Failed Login Timeline
- Top Target Accounts
- Top Source Addresses
- Brute-Force Candidates
- Risk Score
- Severity

---

## 13. Alert

A Splunk alert is created using the brute-force detection query.

The alert is triggered when the configured threshold is reached.

The alert provides information that can be investigated by a SOC analyst.

---

## 14. Investigation

The SOC analyst reviews:

1. Target account
2. Source address
3. Number of failed attempts
4. Logon Type
5. Failure Reason
6. Status and Sub Status
7. Related successful logons
8. Event timeline

The activity can then be classified as:

- False Positive
- Potential True Positive

Repeated failed logons alone do not prove that an account was compromised.

---

## 15. Expected Outcome

After completing the project, the system should be able to:

- Collect Windows Security Events
- Search Event ID 4624 and 4625
- Detect repeated failed logons
- Identify targeted accounts
- Identify source addresses
- Display authentication activity
- Calculate a project risk score
- Generate a Splunk alert
- Support SOC investigation
- Produce an incident report

---

## 16. Learning Outcomes

This project provides practical experience with:

- SIEM
- Windows Security Logs
- Event IDs
- SPL
- Log Analysis
- Detection Engineering
- Alerting
- Dashboard Creation
- SOC Investigation
- Incident Reporting

---

## 17. Disclaimer

This project is intended for cybersecurity education and an authorized
personal lab environment.

Testing should only be performed on systems, accounts, and networks for
which the tester has explicit permission.