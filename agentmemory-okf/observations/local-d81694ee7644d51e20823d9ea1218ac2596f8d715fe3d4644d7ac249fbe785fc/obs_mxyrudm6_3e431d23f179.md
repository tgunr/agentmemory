---
type: CommandRun
title: Gmail envelope search via himalaya CLI
description: Searched gmail account for emails after 2026-12-20
resource: agentmemory://observation/obs_mxyrudm6_3e431d23f179
tags: ["himalaya CLI", "Gmail envelope search", "email CLI", "commandrun"]
timestamp: 2026-12-22T14:00:44.142781+00:00
source: agentmemory
session_id: local-d81694ee7644d51e20823d9ea1218ac2596f8d715fe3d4644d7ac249fbe785fc
importance: 3
confidence: 1
---
# Summary

A terminal command ran the himalaya CLI to search Gmail envelopes for messages after 2026-12-20, successfully returning a truncated list of approximately 60 emails with IDs, flags, sender addresses, and dates.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail -s 60 'after 2026-12-20' 2&>1 | awk -F'┆' '{print $1 $2 $4 $5}' | head -60
- Tool: terminal, status: ok, duration: 956ms, task_id: cron:4146a8cc1cca:30f6951c7c444f6e908164232eeab6eb
- Returned ~60 email envelopes with ID, FLAGS, FROM, and DATE columns from gmail account
- Senders include Quora Digest, Shapr3D, davec@mac.com, Ground News, WebCatalog, Starlink, Google AI Studio, Nextdoor, Google Payments, Atomm

## Concepts
- himalaya CLI
- Gmail envelope search
- email CLI

_Importance: 3 · Confidence: 1_
