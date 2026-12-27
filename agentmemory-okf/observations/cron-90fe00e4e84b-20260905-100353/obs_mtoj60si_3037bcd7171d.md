---
type: CommandRun
title: Himalaya template send fails to save message to Sent folder
description: SMTP send appears to succeed, but IMAP copy into the Sent folder fails with a missing-folder NO response.
resource: agentmemory://observation/obs_mtoj60si_3037bcd7171d
tags: ["Himalaya email CLI", "SMTP sending", "IMAP Sent folder", "PLAIN authentication", "folder existence check", "commandrun"]
timestamp: 2026-09-05T15:21:19.742130+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 4
confidence: 1
---
# Summary

The test email was sent through SMTP, but Himalaya failed when trying to file a copy in the IMAP Sent folder because that folder was not found or accessible. The zero exit status means the failure would be missed by exit-code-only checks, so log inspection is needed. This affects confidence in the mail-sending workflow.

## Facts
- Command ran himalaya template send with stdin from /tmp/him-tmpl2.eml and --debug, filtering logs for SMTP, auth, folder, and error terms.
- IMAP authentication succeeded using PLAIN after XOAuth2 and Plain were attempted; password authentication was configured.
- A new SMTP context was built and a message was sent to smtp.gmail.com over TLS.
- Himalaya attempted to add the message to the IMAP folder Sent with the seen flag; the folder was UTF-7 encoded as Sent.
- The command reported: unexpected NO response: Folder doesn't exist. (Failure), while the process exit code was 0.

## Concepts
- Himalaya email CLI
- SMTP sending
- IMAP Sent folder
- PLAIN authentication
- folder existence check

## Files
- `/tmp/him-tmpl2.eml`

_Importance: 4 · Confidence: 1_
