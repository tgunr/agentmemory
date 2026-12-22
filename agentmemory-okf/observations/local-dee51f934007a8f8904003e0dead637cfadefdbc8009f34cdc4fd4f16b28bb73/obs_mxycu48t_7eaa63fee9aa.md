---
type: CommandRun
title: Himalaya envelope list exported to text files
description: Terminal command extracted email envelopes from default and gmail accounts
resource: agentmemory://observation/obs_mxycu48t_7eaa63fee9aa
tags: ["himalaya CLI", "email envelope extraction", "terminal command", "commandrun"]
timestamp: 2026-12-22T07:00:37.757299+00:00
source: agentmemory
session_id: local-dee51f934007a8f8904003e0dead637cfadefdbc8009f34cdc4fd4f16b28bb73
importance: 5
confidence: 1
---
# Summary

A terminal command ran himalaya envelope list for two mail accounts (default and gmail) with page-size 120, saving output to /tmp/def.txt and /tmp/gm.txt. Both commands exited successfully with code 0. The files contain 123 and 125 lines respectively, totaling 248 lines of envelope data.

## Facts
- Terminal command executed with exit code 0
- /opt/homebrew/bin/himalaya envelope list --account default --page-size 120 > /tmp/def.txt succeeded (def exit=0)
- /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 120 > /tmp/gm.txt succeeded (gm exit=0)
- /tmp/def.txt has 123 lines, /tmp/gm.txt has 125 lines, 248 total lines
- Task ID: cron:4146a8cc1cca:3eb7621715104fc8a9e1326d9027cda6

## Concepts
- himalaya CLI
- email envelope extraction
- terminal command

## Files
- `/tmp/def.txt`
- `/tmp/gm.txt`

_Importance: 5 · Confidence: 1_
