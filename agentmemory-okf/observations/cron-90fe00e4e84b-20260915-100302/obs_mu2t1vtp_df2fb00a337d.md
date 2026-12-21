---
type: FileRead
title: Alert delivery patterns for cron backup reports
description: Reference doc in the sanoid-syncoid-operations skill
resource: agentmemory://observation/obs_mu2t1vtp_df2fb00a337d
tags: ["himalaya CLI email", "sendmail fallback", "osascript display dialog", "AppleScript argv", "cron job alerts", "sanoid timer", "syncoid autosnap freshness", "ZFS zpool status", "fileread"]
timestamp: 2026-09-15T15:06:49.305537+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260915_100302
importance: 5
confidence: 1
---
# Summary

The skill reference documented how cron-driven backup reports deliver alerts from the mac: email via himalaya with a sendmail fallback, plus a sticky macOS osascript dialog. The key operational gotchas are the reproducible himalaya mail-parser panic and the -2741 AppleScript compile errors caused by as critical and System Events wrappers.

## Facts
- backup-check-monthly.py and similar cron-driven reports deliver alerts via two channels: a macOS sticky osascript modal dialog and email to davec@polymicro.net, both fired from the mac, not from pve.root.
- Default email uses himalaya: himalaya message send "$(cat message.eml)" 2>&1; it can crash with an upstream mail-parser panic (mail-parser-0.9.4/src/core/message.rs:89, index out of bounds: len is 0 but index is 0), triggered by specific header/whitespace patterns in the EML, not content size.
- Fallback on that panic: /usr/sbin/sendmail -i -f davec@polymicro.net davec@polymicro.net < message.eml, expect rc=0; delivered messages append to /var/mail/davec (local mbox), verified with ls -la /var/mail/davec and watching size grow.
- Working macOS dialog pattern: save an AppleScript with on run argv using display dialog alertBody with title alertTitle buttons {"OK"} default button "OK" giving up after 60 to /tmp/backup-alert.scpt, then osascript /tmp/backup-alert.scpt "Backup Check - ALERT" "$(cat body.txt)"; returns button returned:OK, gave up:false on click and gave up:true on timeout.
- Patterns that fail with -2741 ("Expected class name but found application constant or consideration"): tell application "System Events" ... display dialog ... as critical, and single-line heredoc versions with as critical buttons {"OK"}. Fix: drop the System Events wrapper and the as critical modifier, or split into a saved .scpt with on run argv.
- For fire-and-forget use osascript -e 'display notification "summary" with title "Backup Check - ALERT" sound name "Sosumi"'; combine notification for immediate attention with the modal dialog for persistence.
- backup-check-monthly.py lives at /Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py (7020 bytes as of 2026-07-08); it runs ssh pve.root 'systemctl is-active sanoid.timer', walks alpha/data, alpha/root, alpha/save, alpha/vz, alpha/www, alpha/photo for autosnap freshness, checks syncoid --no-privilege-elevation running or hung, checks zpool status tank and zfs list -o used,avail, and checks the offsite target (currently syncoid.polymic...).

## Concepts
- himalaya CLI email
- sendmail fallback
- osascript display dialog
- AppleScript argv
- cron job alerts
- sanoid timer
- syncoid autosnap freshness
- ZFS zpool status

## Files
- `references/alert-delivery.md`
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 5 · Confidence: 1_
