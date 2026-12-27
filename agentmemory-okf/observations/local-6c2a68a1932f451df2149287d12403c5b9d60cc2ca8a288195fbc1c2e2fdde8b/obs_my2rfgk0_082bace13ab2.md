---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Terminal command listing email headers from Gmail account
resource: agentmemory://observation/obs_my2rfgk0_082bace13ab2
tags: ["himalaya CLI", "email envelope listing", "Gmail account access", "commandrun"]
timestamp: 2026-12-25T09:00:12.816948+00:00
source: agentmemory
session_id: local-6c2a68a1932f451df2149287d12403c5b9d60cc2ca8a288195fbc1c2e2fdde8b
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list Gmail email envelopes with page size 25, successfully returning a formatted table of recent emails. The output shows multiple Hermes Agent reply threads and various newsletters dated December 24-25, 2026.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 piped through head -60
- Status: ok, duration 856 ms, task_id cron:4146a8cc1cca:c8475a2fd8eb48ada2e36f6856aaf6c4
- Output table includes columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Multiple Re: Hermes Agent threads from davec@mac.com dated 2026-12-24 and 2026-12-25
- Other senders include Quora Digest, Ground News, Kilo, MyMiniFactory, Jean-Christophe Helary

## Concepts
- himalaya CLI
- email envelope listing
- Gmail account access

_Importance: 4 · Confidence: 1_
