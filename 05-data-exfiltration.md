# Playbook: Suspected Data Exfiltration

**Trigger:** DLP alert, unusual outbound volume, cloud upload alert, or insider report
**Default severity:** High
**Owner:** SOC L2 | **Escalate to:** Incident Manager / Security Lead

## 1. Triage (first 15 minutes)
- Identify user, device, destination, volume, data type and time window.
- Confirm whether the destination is sanctioned.

## 2. Investigation
- Review proxy, firewall, DLP, cloud app and endpoint logs for transfers.
- Check for archive creation, USB use, personal cloud uploads, mass downloads before the event.

## 3. Containment
- Block destination, suspend the account or session if the activity is ongoing.
- Preserve logs and evidence; involve HR and Legal for insider cases.

## 4. Eradication
- Remove attacker access or tooling; close the exfiltration path.

## 5. Recovery and closure
- Assess impact with data owners and Legal. Notify as required. Add DLP and detection rules and close with report.

## 6. Evidence to record in the ticket
- Alert ID, timestamps (UTC), affected user / host / IP
- Actions taken, by whom, and when
- IOCs found and where they were blocked
- Root cause, lessons learned, detection improvements
- MITRE ATT&CK techniques observed
