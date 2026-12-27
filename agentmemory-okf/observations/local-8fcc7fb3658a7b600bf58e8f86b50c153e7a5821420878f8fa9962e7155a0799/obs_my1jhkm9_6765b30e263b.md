---
type: CommandRun
title: Himalaya email client version check via terminal
description: Ran /opt/homebrew/bin/himalaya --version; date
resource: agentmemory://observation/obs_my1jhkm9_6765b30e263b
tags: ["himalaya", "email client", "terminal command", "commandrun"]
timestamp: 2026-12-24T12:30:08.289903+00:00
source: agentmemory
session_id: local-8fcc7fb3658a7b600bf58e8f86b50c153e7a5821420878f8fa9962e7155a0799
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to check himalaya version and system date. It completed successfully with exit code 0, confirming himalaya v2.1.0 is installed on macOS aarch64 with extensive email protocol support enabled. This verifies the email client environment is available and functional.

## Facts
- Command: /opt/homebrew/bin/himalaya --version; date
- Himalaya version: v2.1.0
- Build: macos aarch64, git: unknown
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Exit code: 0, status: ok, duration: 751 ms

## Concepts
- himalaya
- email client
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
