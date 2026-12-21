---
type: CommandRun
title: himalaya envelope list failed for both email accounts
description: cron task triage-4146a8cc, cwd /private/tmp
resource: agentmemory://observation/obs_mxwqysii_c53420c0216f
tags: ["himalaya CLI", "email envelope retrieval", "cron job", "exit code 2", "commandrun"]
timestamp: 2026-12-21T04:00:38.106037+00:00
source: agentmemory
session_id: local-9ced39f7d86bdb1f7acf1468568a02e957b521066c7a1f467e8adb45320b0e0f
importance: 5
confidence: 1
---
# Summary

A cron-triggered shell command attempted to retrieve email envelopes via the himalaya CLI for two accounts (default and gmail), saving JSON to /tmp. Both invocations failed with exit code 2 and produced empty output files, indicating a likely configuration or authentication problem that prevented envelope listing.

## Facts
- Command ran: for acct in default gmail; do /opt/homebrew/bin/himalaya envelope list --account $acct --page-size 120 -o json > /tmp/triage-$acct.json 2>/tmp/triage-$acct.err; done
- Both accounts (default, gmail) exited with code 2
- Output files /tmp/triage-default.json and /tmp/triage-gmail.json are 0 bytes
- Error output redirected to /tmp/triage-default.err and /tmp/triage-gmail.err
- Task ID: cron:4146a8cc1cca:6d01773d43b74f69bec7eb1fce17e71a
- Command duration: 129ms, terminal exit code 0

## Concepts
- himalaya CLI
- email envelope retrieval
- cron job
- exit code 2

## Files
- `/tmp/triage-default.json`
- `/tmp/triage-gmail.json`
- `/tmp/triage-default.err`
- `/tmp/triage-gmail.err`

_Importance: 5 · Confidence: 1_
