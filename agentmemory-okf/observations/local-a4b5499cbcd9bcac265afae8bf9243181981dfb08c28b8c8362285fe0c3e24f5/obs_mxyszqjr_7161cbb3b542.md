---
type: CommandRun
title: himalaya email search for deadline-related messages
description: Cron task searched default and gmail accounts via himalaya CLI
resource: agentmemory://observation/obs_mxyszqjr_7161cbb3b542
tags: ["himalaya email CLI", "email envelope search", "cron job", "commandrun"]
timestamp: 2026-12-22T14:32:53.799024+00:00
source: agentmemory
session_id: local-a4b5499cbcd9bcac265afae8bf9243181981dfb08c28b8c8362285fe0c3e24f5
importance: 3
confidence: 1
---
# Summary

A scheduled cron task used the himalaya CLI to search two email accounts for messages after 2026-12-20 containing "deadline" in the body. The default account had no matches, while the gmail account found four reply emails about "Hermes Agent" from davec@mac.com on 2026-12-22. The command completed successfully with no errors.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope search --account default --page-size 30 "after 2026-12-20 and body deadline" and same for gmail account
- Default account search returned empty results (no matching emails)
- Gmail account returned 4 emails, all subject "Re: Hermes Agent", from davec@mac.com, dated 2026-12-22 between 03:31 and 07:01-06:00, sizes 8.50-10.62 KiB
- Exit code 0, no error, duration 2209ms
- Task ID: cron:4146a8cc1cca:dd1dcbdd0f4044f1aa0f88c3fc8c2cfc

## Concepts
- himalaya email CLI
- email envelope search
- cron job

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
