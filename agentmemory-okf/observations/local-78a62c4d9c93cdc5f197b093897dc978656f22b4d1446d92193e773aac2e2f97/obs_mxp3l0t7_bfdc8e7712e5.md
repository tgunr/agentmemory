---
type: CommandRun
title: Search email envelopes via Himalaya
description: Executing CLI command to list emails for a specific date
resource: agentmemory://observation/obs_mxp3l0t7_bfdc8e7712e5
tags: ["CLI email client", "himalaya", "envelope search", "JSON output", "commandrun"]
timestamp: 2026-12-15T19:31:41.275970+00:00
source: agentmemory
session_id: local-78a62c4d9c93cdc5f197b093897dc978656f22b4d1446d92193e773aac2e2f97
importance: 3
confidence: 1
---
# Summary

The user executed a Himalaya CLI command to search for email envelopes received on 2026-12-14. The command returned a JSON list of messages with metadata like ID, subject, sender, and timestamp.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account default --json "date 2026-12-14"
- Date searched: 2026-12-14
- Found multiple envelopes including subjects: "Hundreds of papers use random numbers", "Sign in to Nous Research", and "Order #AD1314 confirmed"

## Concepts
- CLI email client
- himalaya
- envelope search
- JSON output

_Importance: 3 · Confidence: 1_
