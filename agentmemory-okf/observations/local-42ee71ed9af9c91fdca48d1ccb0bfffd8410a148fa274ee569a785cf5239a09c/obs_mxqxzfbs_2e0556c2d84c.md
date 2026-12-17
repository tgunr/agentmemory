---
type: CommandRun
title: Check Himalaya email client version and list envelopes
description: Running terminal commands to inspect local email state
resource: agentmemory://observation/obs_mxqxzfbs_2e0556c2d84c
tags: ["himalaya email client", "email envelope", "syncoid-runner", "cron job notifications", "commandrun"]
timestamp: 2026-12-17T02:30:27.928186+00:00
source: agentmemory
session_id: local-42ee71ed9af9c91fdca48d1ccb0bfffd8410a148fa274ee569a785cf5239a09c
importance: 2
confidence: 1
---
# Summary

The user executed terminal commands to verify the installation of the Himalaya email client and inspect the most recent email envelopes. This reveals the presence of automated system notifications from ZFS/syncoid cleanup processes.

## Facts
- Himalaya version is v2.1.0 with support for smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, and maildir
- The command `himalaya envelope list --account default` was used to retrieve recent emails
- Recent emails include several notifications regarding `syncoid-runner` cron jobs on `root@pve`
- Email IDs range from 369438 to 369455 in the provided sample

## Concepts
- himalaya email client
- email envelope
- syncoid-runner
- cron job notifications

_Importance: 2 · Confidence: 1_
