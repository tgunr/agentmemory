---
type: CommandRun
title: Himalaya Gmail envelope listing and date search
description: Terminal command listing Gmail envelopes via himalaya CLI
resource: agentmemory://observation/obs_mxz0fsg7_e074ddb75a23
tags: ["himalaya email CLI", "Gmail envelope listing", "commandrun"]
timestamp: 2026-12-22T18:01:20.071873+00:00
source: agentmemory
session_id: local-01edb6bd70607d0273ed461554aa33d75e55939a9b4d61c3234899d23ce83c12
importance: 3
confidence: 1
---
# Summary

The terminal executed himalaya CLI commands to enumerate Gmail email envelopes. Page 1 contained 41 messages, page 2 displayed the most recent 8 messages from December 16-17, 2026, and a date-specific search for December 22, 2026 returned 21 matching envelopes. All commands completed successfully with exit code 0.

## Facts
- Command: himalaya envelope list --account gmail --page-size 40 --page 1, page 2, and date search 2026-12-22
- Page 1 envelope count: 41
- Page 2 shows 8 emails dated 2026-12-16 to 2026-12-17
- Date search for 2026-12-22 returned 21 envelopes
- Exit code: 0, no error, duration 1904ms
- Task ID: cron:4146a8cc1cca:e17f2425ab9546d79b7d7db01633a540

## Concepts
- himalaya email CLI
- Gmail envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
