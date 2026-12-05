# Playbook: Suspected Ransomware

**Trigger:** Mass file renames/deletions, ransom note, EDR ransomware alert
**Default severity:** Critical
**Owner:** SOC L2 | **Escalate to:** Incident Manager / Security Lead

## 1. Triage (first 15 minutes)
- Declare a major incident immediately and notify the Incident Manager.
- Identify affected hosts and shares. Preserve evidence.

## 2. Investigation
- Identify patient zero, entry vector and timeline. Check for credential dumping, lateral movement, data staging and exfiltration before encryption.
- Check backup integrity and last known good point.

## 3. Containment
- Isolate affected hosts and disable affected accounts. Block known IOCs.
- Protect backups: disconnect or lock backup repositories.
- Do not power off hosts unless instructed, to preserve memory evidence.

## 4. Eradication
- Remove attacker access: reset privileged and service credentials, close the entry vector.
- Rebuild affected systems from clean images.

## 5. Recovery and closure
- Restore data from verified backups in stages, with enhanced monitoring.
- Legal, communications and regulatory notification handled by management. Post-incident review within 5 business days.

## 6. Evidence to record in the ticket
- Alert ID, timestamps (UTC), affected user / host / IP
- Actions taken, by whom, and when
- IOCs found and where they were blocked
- Root cause, lessons learned, detection improvements
- MITRE ATT&CK techniques observed
