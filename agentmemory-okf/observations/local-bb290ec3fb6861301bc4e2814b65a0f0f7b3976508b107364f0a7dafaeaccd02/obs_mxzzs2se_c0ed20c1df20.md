---
type: CommandRun
title: Read Gmail security, Plex sign-in, and newsletter emails
description: Himalaya CLI batch read of four Gmail message IDs (114935, 114926, 114942, 114941)
resource: agentmemory://observation/obs_mxzzs2se_c0ed20c1df20
tags: ["himalaya CLI", "Gmail message read", "security advisory", "CVE-2026-123007", "CVE-2026-98432", "Plex new-sign-in alert", "newsletter unsubscribe", "commandrun"]
timestamp: 2026-12-23T10:30:39.902360+00:00
source: agentmemory
session_id: local-bb290ec3fb6861301bc4e2814b65a0f0f7b3976508b107364f0a7dafaeaccd02
importance: 6
confidence: 1
---
# Summary

A batch Gmail read surfaced three of four messages: a TurnKey security advisory about NGINX and Linux kernel CVEs, a Plex new-sign-in alert from an unfamiliar device, and a Harvey Tools holiday marketing email. Two items (the CVE advisory and the Plex sign-in) are potentially actionable for security triage.

## Facts
- Command ran /opt/homebrew/bin/himalaya message read --account gmail for IDs 114935, 114926, 114942, 114941, piping output through head -30; ID 114941 output was truncated/not visible.
- Email 114935 from TurnKey GNU/Linux (security@turnkeylinux.org), subject "TurnKey security alert - check NGINX and Linux kernel updates", dated 2026-12-23 03:45:02 +0000, to davec@polymicro.net.
- That advisory cites CVE-2026-123007 (NGINX HTTP/2 flaw, exploited in the wild) and CVE-2026-98432 (Linux kernel remote takeover); advises checking kernel and NGINX patches, rebooting to activate a patched kernel, and upgrading TurnKey 17 or earlier since Debian support ended.
- Email 114926 from Plex (noreply@plex.tv), subject "New sign-in to your Plex account", dated 2026-12-22 22:43:56 +0000; new device Plexamp, account tgunr, location Conroe, Texas, IP 98.96.55.218, with a password-change recommendation.
- Email 114942 from Harvey Tools (info@harveywoodworking.com), subject "A Heartfelt Holiday Thank You from Harvey — Merry Christmas & Happy New Year!", dated 2026-12-23 09:01:17 +0000; marketing newsletter sent to davec@polymicro.net with unsubscribe links.

## Concepts
- himalaya CLI
- Gmail message read
- security advisory
- CVE-2026-123007
- CVE-2026-98432
- Plex new-sign-in alert
- newsletter unsubscribe

_Importance: 6 · Confidence: 1_
