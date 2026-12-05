# Playbook: Compromised User Account

**Trigger:** Impossible travel, password spray success, MFA fatigue, or user report
**Default severity:** High
**Owner:** SOC L2 | **Escalate to:** Incident Manager / Security Lead

## 1. Triage (first 15 minutes)
- Confirm which account, last legitimate sign-in, suspicious sign-in details (IP, country, app, device).
- Determine whether the account is privileged.

## 2. Investigation
- Review sign-in logs, audit logs, mailbox activity, new MFA methods, new app consents, forwarding rules.
- Look for lateral movement or data access after the suspicious sign-in.

## 3. Containment
- Reset the password, revoke refresh tokens and sessions, require MFA re-registration.
- Block the attacker IP; disable the account temporarily if needed.

## 4. Eradication
- Remove attacker-created inbox rules, app registrations, MFA methods and delegated access.

## 5. Recovery and closure
- Re-enable with the user, verifying identity through a trusted channel.
- Add conditional access or detection improvements. Close with timeline report.

## 6. Evidence to record in the ticket
- Alert ID, timestamps (UTC), affected user / host / IP
- Actions taken, by whom, and when
- IOCs found and where they were blocked
- Root cause, lessons learned, detection improvements
- MITRE ATT&CK techniques observed
