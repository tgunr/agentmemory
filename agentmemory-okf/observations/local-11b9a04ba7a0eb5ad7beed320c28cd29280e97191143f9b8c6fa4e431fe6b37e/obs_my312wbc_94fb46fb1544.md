---
type: CommandRun
title: himalaya version check executed via terminal
description: Ran /opt/homebrew/bin/himalaya --version; date, exit code 0
resource: agentmemory://observation/obs_my312wbc_94fb46fb1544
tags: ["terminal command execution", "himalaya email client", "version check", "macOS aarch64 build", "commandrun"]
timestamp: 2026-12-25T13:30:22.872143+00:00
source: agentmemory
session_id: local-11b9a04ba7a0eb5ad7beed320c28cd29280e97191143f9b8c6fa4e431fe6b37e
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to verify the himalaya email client version and the current system date. The command succeeded with exit code 0, confirming himalaya v2.1.0 is installed on macOS aarch64 with multiple protocol and backend features enabled.

## Facts
- Command: /opt/homebrew/bin/himalaya --version; date
- himalaya v2.1.0 with features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Build: macos aarch64, git unknown/rev unknown
- System date: Fri Dec 25 07:30:22 CST 2026
- Exit code: 0, no error

## Concepts
- terminal command execution
- himalaya email client
- version check
- macOS aarch64 build

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
