---
type: CommandRun
title: Gmail IMAP mailbox listing works; SELECT of "[Gmail]/All Mail" fails (unquoted name)
description: Python imaplib probe using credentials parsed from himalaya config
resource: agentmemory://observation/obs_mtbh3mat_ceb14db25260
tags: ["IMAP", "imaplib", "Gmail special-use folders", "mailbox name quoting", "himalaya config", "EXAMINE command error", "commandrun"]
timestamp: 2026-08-27T12:02:28.125262+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_070026
importance: 5
confidence: 1
---
# Summary

Attempted to verify Gmail IMAP access directly with imaplib using the himalaya CLI's stored credentials, and the mailbox enumeration succeeded, revealing the full folder hierarchy including Gmail special-use folders and custom folders. However, selecting "[Gmail]/All Mail" failed with a BAD "Could not parse command" error because the folder name contains a space and imaplib does not quote mailbox arguments. The next step is to retry with a quoted mailbox name so the message search can proceed.

## Facts
- Script reads IMAP login and password from ~/.config/himalaya/config.toml via regex on `login = "..."` and `auth.cmd = "echo '...'"` (credentials not echoed).
- Connected to imap.gmail.com:993 with imaplib.IMAP4_SSL and logged in successfully.
- c.list() returned ~35 mailboxes including INBOX, HAM, HOA, Receipts, Serials, Notes, Arrive - Shipments, Developer (+Factor, Xcode subfolders), [Airmail]/Done|Memo|Send Later|Snooze|To Do, and Gmail special folders.
- Gmail special-use flags present: [Gmail]/All Mail (\All), Drafts (\Drafts), Important, Sent Mail (\Sent), Spam (\Junk), Starred, Trash — plus [Gmail] as \Noselect parent.
- c.select('[Gmail]/All Mail', readonly=True) raised imaplib.IMAP4.error: EXAMINE command error: BAD [b'Could not parse command'].
- Cause: mailbox name contains a space; imaplib does not auto-quote arguments, so the name must be wrapped in double quotes (e.g. '"%s"' % mailbox) or escaped before SELECT/EXAMINE.
- Pipeline exit_code 0 is from `head`; the Python step actually failed, so the run must be treated as FAILED.
- SEARCH SINCE 27-Aug-2026 was never executed because the SELECT step raised.
- Environment: /tmp cwd, Python 3.13.2 via pyenv, user home /Users/davec.

## Concepts
- IMAP
- imaplib
- Gmail special-use folders
- mailbox name quoting
- himalaya config
- EXAMINE command error

## Files
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
