---
type: CommandRun
title: List email envelopes via himalaya CLI
description: Ran himalaya envelope list for default and gmail accounts
resource: agentmemory://observation/obs_mxz3ma71_64d6b21f73d0
tags: ["himalaya email client", "email envelope listing", "shell account iteration", "email triage", "commandrun"]
timestamp: 2026-12-22T19:30:21.853454+00:00
source: agentmemory
session_id: local-89115a3b77de6cec6f21ceb90d5c21a55742924ab4e2838d715cac99e49a7f81
importance: 4
confidence: 1
---
# Summary

A terminal command iterated over two email accounts using the himalaya CLI to list envelopes, saving 132 lines of header metadata to /tmp/triage_list.txt. The operation succeeded with no errors and took approximately two seconds.

## Facts
- Executed shell loop over accounts: default and gmail
- Used /opt/homebrew/bin/himalaya envelope list with --page-size 60
- Output redirected to /tmp/triage_list.txt
- wc -l reported 132 lines in the output file
- Command completed with exit code 0 and no error message
- Duration was 2016ms

## Concepts
- himalaya email client
- email envelope listing
- shell account iteration
- email triage

## Files
- `/tmp/triage_list.txt`
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
