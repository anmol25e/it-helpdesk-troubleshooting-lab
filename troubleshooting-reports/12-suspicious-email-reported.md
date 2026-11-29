# Troubleshooting Report #12 — Suspicious Email Reported

**Status:** Resolved (Escalated to Tier 2 / SOC)  
**Issue:** Employee reported a suspected phishing email threatening immediate account lockout.

## 1. Reported Problem

Sarah Jenkins (`sjenkins`) called the Help Desk after receiving an urgent email claiming her NovaTech password would expire in 2 hours unless she clicked a reset link or opened an attached HTML form.

## 2. Initial Investigation

- Asked the user immediately:
  1. Did you click the link, open the attachment, or enter your password? _(Confirmed: No)_
  2. Did you forward the email to anyone else? _(Confirmed: No)_
- Instructed the user not to click anything, reply, or delete the email so headers could be preserved.
- Inspected the sender address, subject line, URL, and attachment type.

## 3. Findings

The email displayed classic phishing indicators of compromise (IOCs):

- **Spoofed external domain:** `it-support@novatech-security-alert.com`
- **Artificial urgency:** 2-hour lockout threat
- **Malicious link & attachment:** Unencrypted `http://novatech-login-verify.xyz/reset` URL and `Account_Reset_Form.html` credential-harvesting attachment.

![Phishing Escalation](../screenshots/12-phishing-escalation.png)

## 4. Resolution

Collected the full email headers, sender address, subject, and timestamp, and escalated the ticket to **Tier 2 / Security Operations (SOC)** to block the sender domain at the email gateway and purge matching messages from other employee mailboxes.

## 5. Verification

Confirmed no credentials were compromised, the SOC escalation ticket was logged with all IOCs, and the user was reminded how to report future suspicious emails.

## 6. Tools Used

Level 1 Phishing Triage Checklist, Email Header/IOC Analysis, SOC Escalation Procedure.

## 7. What I Learned

Level 1 Help Desk technicians act as the first line of defense—confirming whether credentials were exposed, preserving evidence, and escalating quickly prevents a single phishing email from becoming a domain-wide breach.
