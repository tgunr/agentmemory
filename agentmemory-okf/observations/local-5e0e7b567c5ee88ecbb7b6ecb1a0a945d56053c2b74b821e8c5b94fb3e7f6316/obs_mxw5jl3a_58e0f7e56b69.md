---
type: CommandRun
title: Himalaya email read failed due to unsupported --no-headers flag
description: Terminal tool executed a loop over 4 message IDs; all failed with the same argument error
resource: agentmemory://observation/obs_mxw5jl3a_58e0f7e56b69
tags: ["himalaya email CLI", "command-line argument error", "邮件 CLI", "commandrun"]
timestamp: 2026-12-20T18:00:56.710161+00:00
source: agentmemory
session_id: local-5e0e7b567c5ee88ecbb7b6ecb1a0a945d56053c2b74b821e8c5b94fb3e7f6316
importance: 3
confidence: 1
---
# Summary

A terminal command tried to read four email messages via the himalaya CLI with an unsupported --no-headers flag. Every read failed with the same argument error, indicating a script or automation issue with the himalaya command syntax. Despite the failures, the command exited with code 0.

## Facts
- Command attempted to read himalaya messages IDs 369752, 369696, 369697, 369760 using --account default --no-headers
- himalaya message read does not support --no-headers; error: unexpected argument '--no-headers' found
- All four message reads failed identically; exit code was 0 despite errors
- Command duration was 299ms; working directory was /private/tmp

## Concepts
- himalaya email CLI
- command-line argument error
- 邮件 CLI

## Files
- `/tmp`

_Importance: 3 · Confidence: 1_
