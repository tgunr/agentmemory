---
type: CommandRun
title: List Gmail envelopes via himalaya
description: Terminal command listing 25 emails from Gmail account
resource: agentmemory://observation/obs_my2cfaqm_76e35879ecbd
tags: ["himalaya email CLI", "Gmail envelope listing", "cron task", "commandrun"]
timestamp: 2026-12-25T02:00:11.038110+00:00
source: agentmemory
session_id: local-6f5d5be3d45ba73b109e62c3feacb09181513b80836f885576519c212fe84d85
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list Gmail email envelopes with a page size of 25. The command succeeded and returned a formatted table of recent emails, mostly from December 24-25, 2026, including multiple Re: Hermes Agent replies and various newsletters. This appears to be part of a cron-based email monitoring or ingestion workflow.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 piped through head -40
- Command completed successfully in 973ms with no error
- Task ID: cron:4146a8cc1cca:88ed3e3e58bd4184a52b0532fa33424d
- Output table shows emails dated Dec 24-25, 2026 from senders including davec@mac.com, Ground News, Kilo, Quora Digest, MyMiniFactory, Plex, and The Termly Team
- Many messages are Re: Hermes Agent threads from davec@mac.com

## Concepts
- himalaya email CLI
- Gmail envelope listing
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
