---
type: CommandRun
title: Cron email check: Gmail envelope list (page 70)
description: Automated cron task listing recent Gmail envelopes via himalaya
resource: agentmemory://observation/obs_mxyu01by_02519aa4dbcd
tags: ["cron email check", "himalaya CLI", "Gmail envelope listing", "commandrun"]
timestamp: 2026-12-22T15:01:07.390491+00:00
source: agentmemory
session_id: local-8323870671637168a770dfbb35d9cca287145ae068828d4180219946cef7ccd5
importance: 2
confidence: 1
---
# Summary

Automated cron job ran himalaya to list the 70 most recent Gmail envelopes. Output was truncated but shows a mix of service notifications, newsletters, and repeated messages from davec@mac.com spanning Dec 21-22, 2026. No errors occurred.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 70
- Task ID: cron:4146a8cc1cca:88cbcdc12ecf4f66a67b4fa9a6a91696
- Exit status ok, no error, duration 1116 ms
- Output shows emails dated 2026-12-21 and 2026-12-22, truncated after ~40 rows
- Notable senders: VoIP.ms, Plex, davec@mac.com (7+), Makera, Quora, Shapr3D, Ground News, Starlink, Google AI Studio, Nextdoor, Google Payments, Atomm, Google Cloud/Firebase, WebCatalog, MyMiniFactory
- Latest envelope ID 114903 (VoIP.ms, 2026-12-22 09:25-05:00)

## Concepts
- cron email check
- himalaya CLI
- Gmail envelope listing

_Importance: 2 · Confidence: 1_
