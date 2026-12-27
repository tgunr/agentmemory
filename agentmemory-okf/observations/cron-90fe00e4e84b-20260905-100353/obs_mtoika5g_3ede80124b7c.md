---
type: FileRead
title: Alert delivery patterns for cron backup reports
description: Loaded sanoid-syncoid-operations reference for macOS backup-check reports
resource: agentmemory://observation/obs_mtoika5g_3ede80124b7c
tags: ["himalaya email CLI", "sendmail fallback", "mail-parser panic", "osascript display dialog", "macOS sticky alert", "cron backup reports", "sanoid syncoid ZFS operations", "autosnap freshness", "fileread"]
timestamp: 2026-09-05T15:04:25.438040+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 7
confidence: 1
---
# Summary

The loaded reference explains alert delivery for cron-driven backup reports on macOS, covering email fallback and sticky dialogs. It documents recurring himalaya mail-parser crashes and the sendmail fallback, plus osascript patterns that fail with error -2741. The monthly backup-check script location and its checks are also recorded, making the note useful for future operational troubleshooting.

## Facts
- backup-check-monthly.py and similar cron reports send alerts through a macOS sticky dialog and email to davec@polymicro.net; both are fired from the mac, not from pve.root.
- Default email path is himalaya with a configured default SMTP account; himalaya can crash on a mail-parser panic: index out of bounds: the len is 0 but the index is 0 at mail-parser-0.9.4/src/core/message.rs:89.
- The panic is reproducible and tied to specific header/whitespace patterns in the EML payload, not content size; do not debug it, fall back to /usr/sbin/sendmail with -i -f davec@polymicro.net davec@polymicro.net feeding message.eml on standard input, and expect rc 0.
- Verify delivery by checking /var/mail/davec local mbox size growth with ls -la /var/mail/davec.
- Working macOS sticky alert uses a saved /tmp/backup-alert.scpt with on run argv and display dialog giving up after 60; invoke osascript /tmp/backup-alert.scpt with Backup Check - ALERT and body from body.txt; click returns button returned:OK, gave up:false, timeout returns gave up:true.
- Patterns using tell application System Events, as critical, or a single-line heredoc fail with -2741 Expected class name but found application constant or consideration; drop the System Events wrapper and as critical, and split into a saved .scpt with on run argv to avoid the parser.
- For non-blocking alerts use display notification with a sound such as Sosumi for an immediate transient banner; combine it with a modal dialog for persistence.
- The monthly script is at /Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py, 7020 bytes as of 2026-07-08; it runs ssh pve.root systemctl is-active sanoid.timer and related checks, walks alpha/data alpha/root alpha/save alpha/vz alpha/www alpha/photo for autosnap freshness, checks syncoid --no-privilege-elevation running or hung, checks zpool status tank and zfs list -o used,avail, and checks the offsite target.
- The provided excerpt was truncated after the offsite target check, so remaining details are not captured.

## Concepts
- himalaya email CLI
- sendmail fallback
- mail-parser panic
- osascript display dialog
- macOS sticky alert
- cron backup reports
- sanoid syncoid ZFS operations
- autosnap freshness

## Files
- `references/alert-delivery.md`
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`
- `/tmp/backup-alert.scpt`

_Importance: 7 · Confidence: 1_
