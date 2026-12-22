---
type: CommandRun
title: himalaya message read fails with --no-headers flag
description: Attempted to read two email messages via himalaya CLI; --no-headers is unsupported
resource: agentmemory://observation/obs_mxvtrvu2_99d4a3357e32
tags: ["himalaya CLI", "email message reading", "command-line argument error", "commandrun"]
timestamp: 2026-12-20T12:31:28.482023+00:00
source: agentmemory
session_id: local-e7479501b4bfed684bcb06454bb1a37daeb0416beaf186a6b204c762ab41208d
importance: 3
confidence: 1
---
# Summary

The terminal command attempted to read two email messages (IDs 369752 and 369740) using the himalaya CLI with the --no-headers flag, but that flag is not supported by `himalaya message read`. Both invocations returned an argument error, suggesting the intended output formatting via sed/grep/head was never reached. The command's exit code was 0 despite the errors.

## Facts
- Command ran at /private/tmp on 2026-12-20T12:31:28.482023+00:00
- himalaya binary located at /opt/homebrew/bin/himalaya
- Two message IDs targeted: 369752 and 369740
- Account used: default
- Error for both IDs: "unexpected argument '--no-headers' found"
- Usage hint: pass '--no-headers' as a value using '-- --no-headers'
- Exit code was 0 despite the errors

## Concepts
- himalaya CLI
- email message reading
- command-line argument error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
