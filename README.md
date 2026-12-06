# Wazuh SOC Home Lab – Windows 10 Monitoring

## 1. Project Overview

This project demonstrates a basic Security Operations Center (SOC) monitoring environment using Wazuh SIEM and a Windows 10 endpoint.

The objective is to collect Windows security events, monitor endpoint activity, detect authentication failures, and investigate security alerts through the Wazuh dashboard.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| SIEM | Wazuh |
| Wazuh version | 4.14.11 |
| Manager OS | Ubuntu Server |
| Endpoint OS | Windows 10 Pro |
| Endpoint agent ID | 001 |
| Endpoint IP | 192.168.100.7 |
| Log source | Windows Event Channel |
| Additional telemetry | Sysmon |

## 3. Architecture

- Ubuntu Server runs the Wazuh manager and dashboard components.
- Windows 10 runs the Wazuh agent.
- The agent forwards endpoint security events to the Wazuh manager.
- Events and security alerts are reviewed through the Wazuh dashboard.

## 4. Investigations and Observations

### Investigation 01 – Failed Login Detection

**Objective:** Verify that Wazuh can detect failed Windows authentication attempts.

**Activity performed:**
- Generated failed login attempts on the Windows 10 endpoint by entering an incorrect password.
- Reviewed the corresponding Windows Security events.
- Verified that Wazuh received and generated authentication failure alerts.

**Event details:**

| Field | Value |
|---|---|
| Windows Event ID | 4625 |
| Event description | An account failed to log on |
| Windows audit category | Audit Failure |
| Wazuh rule ID | 60122 |
| Wazuh alert level | 5 |
| Rule description | Logon Failure – Unknown user or bad password |
| Logon Type | 2 – Interactive |
| Source IP | 127.0.0.1 |
| Authentication package | Negotiate |
| Status | 0xc000006d |
| Substatus | 0xc000006a |

**Observation:**

Wazuh successfully collected Windows Security Event ID 4625 and generated an authentication failure alert.

Two authentication failure events were visible in the captured Wazuh results.

The source address was 127.0.0.1, indicating a local logon context in this event.

**Result:** Successful detection and collection of failed Windows logon events.

### Additional Observed Events

The Wazuh dashboard also displayed the following endpoint activity:

| Alert | Wazuh Rule ID | Level |
|---|---:|---:|
| Discovery activity executed | 92031 | 3 |
| SecEdit.exe launched from a suspicious location by PowerShell | 92066 | 4 |
| PowerShell process created an executable file in Windows root folder | 92205 | 9 |

These alerts were visible in the dashboard. Further investigation is required to establish the exact activity, context, and whether any of these events represent suspicious behavior.

## 5. Screenshots

Screenshots are included in the `screenshots/` directory.

- Wazuh agent status ![Wazuh](https://github.com/ShravanBk5/homelab/blob/main/screenshots/1.%20Agents.png)
- Windows endpoint overview ![Wazuh](https://github.com/ShravanBk5/homelab/blob/main/screenshots/2.%20Endpoint.png)
- Wazuh security dashboard ![Wazuh](https://github.com/ShravanBk5/homelab/blob/main/screenshots/3.%20Dashboard.png)
- Authentication failure events ![Wazuh](https://github.com/ShravanBk5/homelab/blob/main/screenshots/4.%20Events.png)
- Expanded Event ID 4625 details ![Wazuh](https://github.com/ShravanBk5/homelab/blob/main/screenshots/5.%20Auth%20Event.png)
- Additional Windows discovery and PowerShell alerts

## 6. Key Learning Outcomes

- Deploying and connecting a Windows endpoint to Wazuh.
- Monitoring Windows security events.
- Understanding Windows Event ID 4625.
- Reviewing authentication failure alerts.
- Examining Wazuh rule IDs and alert severity levels.
- Reviewing endpoint discovery and PowerShell-related alerts.

## 7. Future Improvements

- Investigate Sysmon process creation events.
- Perform an account discovery investigation.
- Examine PowerShell execution activity.
- Document additional detection scenarios.
- Explore alert enrichment and incident investigation workflows.

## Disclaimer

This is a personal cybersecurity home lab created for educational and practical SOC monitoring experience. All activities were performed in a controlled virtual environment.
