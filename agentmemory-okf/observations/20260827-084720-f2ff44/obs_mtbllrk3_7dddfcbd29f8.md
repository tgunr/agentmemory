---
type: file_write
title: Wrote strip_platform_env.py script to hermes-gateway-platforms skill
description: skill_manage write_file action
resource: agentmemory://observation/obs_mtbllrk3_7dddfcbd29f8
tags: ["environment variable cleanup", "shell script", "Hermes .env files", "BlueBubbles", "file_write"]
timestamp: 2026-08-27T14:08:33.215931+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

A Python script was written to the hermes-gateway-platforms skill that removes platform-specific environment variables and BlueBubbles comment lines from Hermes .env files, including profile .env files, then collapses excessive blank lines. The file was successfully saved to the skills configuration directory.

## Facts
- File scripts/strip_platform_env.py written to skill hermes-gateway-platforms
- Full path: /Users/davec/.hermes/skills/configuration/hermes-gateway-platforms/scripts/strip_platform_env.py
- Script strips case-insensitive <PLATFORM>_* env var lines and BlueBubbles comment lines from ~/.hermes .env files
- Script collapses 3+ consecutive blank lines to 1
- Operation succeeded: true

## Concepts
- environment variable cleanup
- shell script
- Hermes .env files
- BlueBubbles

## Files
- `scripts/strip_platform_env.py`
- `/Users/davec/.hermes/skills/configuration/hermes-gateway-platforms/scripts/strip_platform_env.py`

_Importance: 5 · Confidence: 1_
