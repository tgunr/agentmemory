---
type: CommandRun
title: Debug IMAP search returns only 1 INBOX message since 20-Aug queries empty
description: Ad-hoc imaplib script /tmp/dbg.py probing Gmail INBOX counts and recent message dates
resource: agentmemory://observation/obs_mta0ret4_da5bb8eb95f7
tags: ["IMAP search debugging", "imaplib IMAP4_SSL", "Gmail IMAP labels vs INBOX", "hardcoded credentials", "date-range mail query (SINCE)", "commandrun"]
timestamp: 2026-08-26T11:37:18.509172+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260826_063013
importance: 4
confidence: 1
---
# Summary

The agent ran a diagnostic IMAP script to verify why date-filtered mail searches were returning nothing. The INBOX contains exactly one message dated 17 Aug 2026, so SINCE 20-Aug and SINCE 25-Aug queries legitimately return zero; the earlier SINCE 1-Aug count of 1 matches that message. Next step would be to list/label-select other mailboxes (e.g., All Mail or a specific label) rather than INBOX, and to move credentials out of the script.

## Facts
- Wrote and ran /tmp/dbg.py using imaplib.IMAP4_SSL against imap.gmail.com port 993 with ssl.create_default_context
- Logged in with a hardcoded Gmail username and app password embedded in the script (credential present in the command — must not be reused; should be rotated and removed from scripts)
- SELECT INBOX returned status OK with EXISTS = 1
- SEARCH ALL -> 1 message; SEARCH SINCE 1-Aug-2026 -> 1; SEARCH SINCE 20-Aug-2026 -> 0; SEARCH SINCE 25-Aug-2026 -> 0; SEARCH UNSEEN -> 0
- TOTAL INBOX: 1; the single message is From: Bob Doyle <Bob@Diacom.com>, Subject: "RE: New contact from DiaCom Corporation!", Date: Mon, 17 Aug 2026 22:01:31 +0000
- Exit code 0; no errors or exceptions in any search query
- Implication: expected recent mail (after 20-Aug) is not in INBOX — likely filtered to another Gmail label/folder or absent, since IMAP SELECT limits searches to the selected mailbox

## Concepts
- IMAP search debugging
- imaplib IMAP4_SSL
- Gmail IMAP labels vs INBOX
- hardcoded credentials
- date-range mail query (SINCE)

## Files
- `/tmp/dbg.py`

_Importance: 4 · Confidence: 1_
