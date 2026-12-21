---
type: CommandRun
title: Locate himalaya CLI binary
description: Verified himalaya email CLI availability on Homebrew path
resource: agentmemory://observation/obs_mtpaauw8_f17acd0dbf62
tags: ["himalaya CLI", "Homebrew installation", "PATH resolution via which", "email client tooling", "commandrun"]
timestamp: 2026-09-06T04:00:55.012289+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_230034
importance: 2
confidence: 1
---
# Summary

A terminal command confirmed the himalaya email CLI is installed and available on PATH at /opt/homebrew/bin/himalaya. This establishes the binary location for subsequent email-related command invocations.

## Facts
- Ran `which himalaya || echo "NOT FOUND"` from cwd /Users/davec
- himalaya binary resolved to /opt/homebrew/bin/himalaya
- Exit code 0; no error
- Confirms Homebrew installation of himalaya on Apple Silicon path prefix /opt/homebrew

## Concepts
- himalaya CLI
- Homebrew installation
- PATH resolution via which
- email client tooling

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
