---
type: CommandRun
title: Search email envelopes via Himalaya
description: Using himalaya cli to filter mail by date
resource: agentmemory://observation/obs_mxozaxoj_0068c1f76d94
tags: ["email client CLI", "himalaya", "envelope search", "commandrun"]
timestamp: 2026-12-15T17:31:52.195056+00:00
source: agentmemory
session_id: local-09d6c0e21f217f7800c57657ae100a477782b24084a7cace3b855a17287d4055
importance: 2
confidence: 1
---
# Summary

The user searched for email envelopes received on 2026-12-15 using the Himalaya CLI. The search returned a JSON list of recent emails, including financial notifications and newsletters.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default --page-size 50 --json "date 2026-12-15"
- Found multiple envelopes including notifications from USAA, Ground News, and Houston Chronicle
- Email IDs identified: 368905, 368904, 368907, 368906, 368917, 368916, 368919

## Concepts
- email client CLI
- himalaya
- envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
