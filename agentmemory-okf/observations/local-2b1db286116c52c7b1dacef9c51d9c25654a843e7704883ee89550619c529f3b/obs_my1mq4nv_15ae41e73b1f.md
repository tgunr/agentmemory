---
type: CommandRun
title: Searched email for deadline, urgent, and action messages via himalaya
description: Cron job scanning default and gmail accounts with envelope search queries
resource: agentmemory://observation/obs_my1mq4nv_15ae41e73b1f
tags: ["himalaya CLI", "envelope search", "email filtering", "cron mail scan", "mail accounts default and gmail", "commandrun"]
timestamp: 2026-12-24T14:00:46.363523+00:00
source: agentmemory
session_id: local-2b1db286116c52c7b1dacef9c51d9c25654a843e7704883ee89550619c529f3b
importance: 3
confidence: 1
---
# Summary

A cron job ran a himalaya envelope search across the default and gmail accounts for deadline, urgent, action, and expires keywords. The results were dominated by promotional mail, with only a few actionable items such as a TurboTax information confirmation and a TurnKey 19.1 release announcement. The command finished successfully, but the output was truncated, so later query results may be incomplete.

## Facts
- Command looped over accounts default and gmail and ran himalaya envelope search for queries: body deadline, body urgent, subject deadline, subject urgent, subject action, body expires, and subject due.
- Himalaya binary path used: /opt/homebrew/bin/himalaya.
- Subject-deadline query returned no results; subject-urgent returned only the Trending on Nextdoor message "Urgent 🚨" (ID 369446, 2026-12-16).
- Body-urgent returned "TurnKey 19.1 release" from TurnKey GNU/Linux (ID 369461, 2026-12-17) plus the Nextdoor urgent message.
- Subject-action surfaced TurboTax "Action requested: Confirm your 2026 info now" (ID 367963, 2026-12-03), plus Kickstargogo AI ring emails, KSGadgets GO3S, D-Wave CES 2027, and BackerPilot TIKZER.
- Most other results were marketing/promotional mail from senders including Willis Animal Hospital, Ground News, ROCKLER, Texas Gardener, Cornell Lab Bird Academy, Monk JCB, DAV, Instagram, Midjourney, and Sub Club.
- Command completed with status ok, no error, duration 14656 ms, and output was truncated mid-stream after the body expires results.
- Task ID: cron:4146a8cc1cca:f093b80837764c54a8978e030d7caece; tool call ID: call_51e096a49b63ab78f581d861.

## Concepts
- himalaya CLI
- envelope search
- email filtering
- cron mail scan
- mail accounts default and gmail

_Importance: 3 · Confidence: 1_
