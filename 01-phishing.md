# Playbook: Phishing Email

**Trigger:** User report, email security alert, or Sentinel alert for malicious email
**Default severity:** Medium (High if credentials entered or attachment executed)
**Owner:** SOC L2 | **Escalate to:** Incident Manager / Security Lead

## 1. Triage (first 15 minutes)
- Confirm the report: sender, subject, received time, recipients.
- Check email headers: SPF, DKIM, DMARC results, Return-Path, originating IP.
- Check if any user clicked or opened (proxy, Defender, mail logs).

## 2. Investigation
- Extract URLs, domains, IPs, attachment hashes. Check reputation (VirusTotal, URLScan, AbuseIPDB). Detonate in sandbox if needed.
- Search for the same sender, subject or URL across all mailboxes.
- Check sign-ins for users who clicked: unusual IPs, new MFA registrations, new inbox rules.

## 3. Containment
- Block sender, domain and URL at email gateway and proxy.
- Purge the message from all mailboxes.
- If credentials entered: reset password, revoke sessions, review MFA methods.
- If attachment executed: isolate the endpoint and follow the Malware playbook.

## 4. Eradication
- Remove malicious inbox rules and OAuth app consents.
- Add IOCs to threat intelligence lists.

## 5. Recovery and closure
- Notify affected users with guidance. Confirm no further activity for 24 to 48 hours.
- Update awareness material and detection rules; close with report.

## 6. Evidence to record in the ticket
- Alert ID, timestamps (UTC), affected user / host / IP
- Actions taken, by whom, and when
- IOCs found and where they were blocked
- Root cause, lessons learned, detection improvements
- MITRE ATT&CK techniques observed
