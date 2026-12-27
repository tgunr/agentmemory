---
type: CommandRun
title: Himalaya envelope list produced empty JSON files
description: Ran in /tmp, fetching envelopes for default (iCloud) and Gmail accounts
resource: agentmemory://observation/obs_my39nlmg_ac565a9374b9
tags: ["himalaya CLI", "email envelope list", "JSON output redirection", "commandrun"]
timestamp: 2026-12-25T17:30:25.720082+00:00
source: agentmemory
session_id: local-1e36cc02679216d8454b30a6dc688a90d78a7e3ec989fbba286098def1a96695
importance: 5
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list email envelopes for the default (iCloud) and Gmail accounts, saving JSON output to /tmp/icloud_env.json and /tmp/gmail_env.json. Both files are empty (0 bytes) despite a successful exit code, indicating no envelopes were returned or an underlying fetch/auth issue.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 120 -o json redirected to /tmp/icloud_env.json
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 120 -o json redirected to /tmp/gmail_env.json
- wc -c shows both icloud_env.json and gmail_env.json are 0 bytes
- Exit code 0, no error message returned

## Concepts
- himalaya CLI
- email envelope list
- JSON output redirection

## Files
- `/tmp/icloud_env.json`
- `/tmp/gmail_env.json`

_Importance: 5 · Confidence: 1_
