---
type: Fact
title: # Fix forgot password email delivery

source: hermes
session_id: local-a6d25dd38
description: # Fix forgot password email delivery

source: hermes
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
resource: hermes://session/local-a6d25dd384c2c911205a9d16e7d51a3
resource: agentmemory://memory/mem_mxq0d658_9d3807dfcfcf
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Documents/Hermes"]
timestamp: 2026-12-16T10:49:13.912Z
source: agentmemory
strength: 7
---
# Content

# Fix forgot password email delivery

source: hermes
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
resource: hermes://session/local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21

# Conversation

- **Session ID:** `local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-15T19:11:19Z
- **Messages:** 97
- **CWD:** `/Users/davec/Documents/Hermes`
- **Tokens:** 82003 in / 27983 out

---

### 👤 User — 2026-12-15T19:11:53Z

I am not receiving an email on "Forgot Password" from the admin on the website

### 🤖 Assistant — 2026-12-15T19:12:17Z

Couple of quick things that fix this most of the time, then what I need from you to dig in:

1. **Spam / Junk / "Promotions"** — reset mails from small sites land there constantly. Search all folders for the site's name.
2. **Wrong address on file** — the admin may have a typo in your account email. Confirm which address the site has.
3. **Mail provider blocking it** — iCloud and Gmail silently drop mail from domains with broken DNS (no SPF/DKIM/DMARC, or a domain that looks spammy).
4. **The site itself isn't sending** — misconfigured SMTP is extremely common; the admin may need to check their mail logs.

Give me the **website/domain** (and which address you expect the mail at), and I can:
- check the domain's SPF/DKIM/DMARC and MX records to see if the mail is even deliverable,
- search your Apple Mail store for the message in case it was filed away,
- and tell you exactly what to send the admin if it's on their side.

### 👤 User — 2026-12-15T19:13:42Z

carltoncrafted.com

### 🤖 Assistant — 2026-12-15T19:13:57Z

**Tool call: terminal**

```json
{
  "command": "echo \"=== MX ===\"; dig +short MX carltoncrafted.com; echo \"=== SPF/TXT ===\"; dig +short TXT carltoncrafted.com; echo \"=== DMARC ===\"; dig +short TXT _dmarc.carltoncrafted.com; echo \"=== A ===\"; dig +short A carltoncrafted.com; echo \"=== NS ===\"; dig +short NS carltoncrafted.com"
}
```

**Tool call: terminal**

```json
{
  "command": "for s in default mail dkim google selector1 selector2 resend sendgrid mandrill smtp; do r=$(dig +short TXT $s._domainkey.carltoncrafted.com); [ -n \"$r\" ] && echo \"$s: $r\"; done; echo \"--- done\""
}
```

### 🤖 Assistant — 2026-12-15T19:14:10Z

**Tool call: skill_view**

```json
{
  "name": "carltoncrafted-website"
}
```

**Tool call: terminal**

```json
{
  "command": "echo \"=== MTA-STS / TLS-RPT ===\"; dig +short TXT _mta-sts.carltoncrafted.com; dig +short TXT _smtp._tls.carltoncrafted.com; echo \"=== CAA ===\"; dig +short CAA carltoncrafted.com; echo \"=== DKIM broad sweep ===\"; for s in default mail dkim k1 k2 s1 s2 s3 2023 2024 2025 2026 resend sendgrid mandrill smtp cm postmark sparkpost amazon ses zoho proton; do r=$(dig +short TXT ${s}._domainkey.carltoncrafted.com); [ -n \"$r\" ] && echo \"FOUND $s: $r\"; done; echo \"=== done ===\""
}
```

### 🤖 Assistant — 2026-12-15T19:14:29Z

**Tool call: terminal**

```json
{
  "command": "timeout 40 ssh -o BatchMode=yes -o ConnectTimeout=8 root@10.1.2.1 'cd /alpha/sites/cc && grep -rniE \"forgot|reset.*pass|mail\\(|phpmailer|smtp|sendmail\" --include=*.php . | head -60; echo \"=== sendmail/msmtp ===\"; ls -l /usr/sbin/sendmail /usr/lib/sendmail 2>&1; which msmtp ssmtp 2>&1; echo \"=== php mail cfg ===\"; php -i 2>/dev/null | grep -iE \"^sendmail_path|^SMTP|^smtp_port\"'",
  "timeout": 60
}
```

### 🤖 Assistant — 2026-12-15T19:14:37Z

**Tool call: terminal**

```json
{
  "command": "timeout 60 ssh -o BatchMode=yes -o ConnectTimeout=8 root@10.1.2.1 'cd /alpha/sites/cc && grep -rniE \"forgot|password_reset|reset_password|mail\\(|phpmailer|smtp\" . --include=\"*.php\" | grep -viE \"^\\./designs\" | head -50; echo \"=== MTA ===\"; readlink -f /usr/sbin/sendmail; dpkg -S /usr/sbin/sendmail 2>/dev/null; systemctl is-active postfix exim4 2>&1; echo \"=== mailq ===\"; mailq 2>&1 | tail -20'",
  "timeout": 90
}
```

### 🤖 Assistant — 2026-12-15T19:15:17Z

**Tool call: terminal**

```json
{
  "command": "timeout 60 ssh -o BatchMode=yes -o ConnectTimeout=8 root@10.1.2.1 'cd /alpha/sites/cc && ls -la admin/ 2>&1 | head -30; echo \"=== 
