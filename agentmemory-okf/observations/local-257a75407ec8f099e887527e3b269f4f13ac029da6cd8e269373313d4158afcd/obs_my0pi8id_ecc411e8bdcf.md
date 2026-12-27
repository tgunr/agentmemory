---
type: CommandRun
title: Himalaya gmail envelope list (cron)
description: Cron job fetched up to 70 email envelopes from gmail account
resource: agentmemory://observation/obs_my0pi8id_ecc411e8bdcf
tags: ["email CLI", "himalaya", "cron job", "commandrun"]
timestamp: 2026-12-23T22:30:50.773598+00:00
source: agentmemory
session_id: local-257a75407ec8f099e887527e3b269f4f13ac029da6cd8e269373313d4158afcd
importance: 2
confidence: 1
---
# Summary

A scheduled cron task invoked himalaya to list up to 70 email envelopes from the gmail account. The filtered output was empty, indicating no matching envelope lines were returned. The command completed successfully with exit code 0.

## Facts
- Command used himalaya envelope list --account gmail -s 70 with PAGER=cat
- Output was empty (no matching lines after grep/awk filtering)
- Exit code 0, no error

## Concepts
- email CLI
- himalaya
- cron job

_Importance: 2 · Confidence: 1_
