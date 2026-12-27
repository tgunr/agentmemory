---
type: CommandRun
title: Reviewed cron email triage outputs and pitfalls
description: Inspected latest files in ~/.hermes/cron/output/4146a8cc1cca to recover operational guidance for scheduled mail triage.
resource: agentmemory://observation/obs_mxzyphi7_d306c7fecd8e
tags: ["email triage", "Gmail IMAP search pitfalls", "himalaya", "Mail.app Envelope Index and EMLX fallback", "cron headless mail sourcing", "HTML email decoding and quoted-printable", "commandrun"]
timestamp: 2026-12-23T10:00:39.391017+00:00
source: agentmemory
session_id: local-b41be683459808cc55cd0f695f3c11bd83ee35217d833439e0fbf98dd83c9592
importance: 7
confidence: 1
---
# Summary

The command inspected recent cron output files to recover a reusable email-triage playbook. The main value is a set of failure modes and headless mail-source fallbacks that prevent false "no mail" conclusions and duplicate sends.

## Facts
- Command ran `cd ~/.hermes/cron/output/4146a8cc1cca` then for the 4 newest files printed text after headings `## Output`, `## Result`, or `## Response`, limited to 40 lines each.
- File `2026-12-23_03-31-37.md` defines the desired output shape as Needs attention now, Replies to approve, Actions without replies, Waiting on others, Reference/noise summary, and Coverage and failures.
- Documented pitfalls include treating unread as important, missing earlier unanswered questions in long threads, and retrying after SMTP succeeded but save-to-Sent failed, which can duplicate mail.
- A Gmail IMAP search returning 0 is inconclusive: address-shaped FROM filters can miss present messages, so search a token known to be in the message such as SUBJECT id, TEXT username, or bare FROM domain-part on the same connection; an empty result describes the index, not the mailbox.
- Vendor/helpdesk threads may be in Trash and HTML-only; search `[Gmail]/Trash` alongside INBOX and All Mail, decode quoted-printable HTML with `part.get_payload(decode=True)`, strip script/style tags and tags, unescape entities, and remove the `##- Please type your reply above this line -##` banner; quoted history can reconstruct the exchange.
- If himalaya reports auth failure for a dead Gmail app password, a read-only headless fallback is sqlite-querying `~/Library/Mail/V*/.../Envelope Index` for envelope metadata and parsing `.emlx` files for bodies, with no GUI session needed; label this degraded source in coverage.
- Stale himalaya configs can fail misleadingly: pre-v2 configs resolving auto backends produce `No backend matching auto is configured`; migrate to v2 keys such as `accounts.<name>.imap.server`, `imap.sasl.plain.password.command`, and the SMTP equivalents before concluding credentials are invalid.
- Verify the mail source before declaring it missing: a run reporting no connected headless source may not have looked, since an OAuth connector showing connected false or a GUI-only connector does not rule out a configured himalaya IMAP account; run `himalaya --version` then `envelope list` per account and use the absolute path `/opt/homebrew/bin/himalaya` if cron PATH lacks it.
- GUI-dependent connectors such as apple-mcp driving Mail.app via AppleScript can hang or time out when the screen is locked or no GUI session exists, a common cron condition; use headless IMAP via himalaya or a Gmail API integration instead.
- The verification checklist visible in the output requires requested folders and time windows to be fully covered or gaps stated, and every disposition to have a reason traceable to thread content.

## Concepts
- email triage
- Gmail IMAP search pitfalls
- himalaya
- Mail.app Envelope Index and EMLX fallback
- cron headless mail sourcing
- HTML email decoding and quoted-printable

## Files
- `~/.hermes/cron/output/4146a8cc1cca/2026-12-23_03-31-37.md`
- `~/.hermes/cron/output/4146a8cc1cca`

_Importance: 7 · Confidence: 1_
