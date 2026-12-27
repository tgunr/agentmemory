---
type: CommandRun
title: Himalaya email read fails due to unsupported --no-headers flag
description: Terminal command attempting to read emails via himalaya CLI
resource: agentmemory://observation/obs_mxw5jlc3_5147ad30533a
tags: ["himalaya CLI", "command line arguments", "terminal command execution", "commandrun"]
timestamp: 2026-12-20T18:00:57.027644+00:00
source: agentmemory
session_id: local-5e0e7b567c5ee88ecbb7b6ecb1a0a945d56053c2b74b821e8c5b94fb3e7f6316
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read three email messages using the himalaya CLI with the --no-headers flag, but the flag is not recognized by the himalaya message read subcommand. All three invocations produced argument errors, though the process exited with code 0. The correct usage per the error hint is to pass '--no-headers' after a '--' separator.

## Facts
- Executed himalaya message read for message IDs 114801 and 114751 with --account gmail, and 369793 with --account default
- All three invocations failed with error: unexpected argument '--no-headers' found
- Himalaya usage hint suggests passing '--no-headers' as a value via '-- --no-headers'
- Command duration was 269ms; overall exit code was 0 despite stderr errors
- himalaya binary located at /opt/homebrew/bin/himalaya

## Concepts
- himalaya CLI
- command line arguments
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
