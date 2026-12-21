---
type: CommandRun
title: Downloaded OpenCode config schema to /tmp
description: Fetched opencode.ai/config.json using curl in /tmp
resource: agentmemory://observation/obs_mrtm4qf4_1642e64b84cc
tags: ["OpenCode configuration schema", "curl download", "JSON schema", "commandrun"]
timestamp: 2026-07-20T19:23:44.701362+00:00
source: agentmemory
session_id: 20260720_141942_a3ced1
importance: 2
confidence: 1
---
# Summary

A terminal command downloaded the OpenCode configuration schema from opencode.ai into /tmp/opencode_schema.json. The download succeeded and produced a 38086-byte JSON file.

## Facts
- Command ran: cd /tmp && curl -sL https://opencode.ai/config.json -o opencode_schema.json
- curl exited with status 0
- Downloaded file is 38086 bytes

## Concepts
- OpenCode configuration schema
- curl download
- JSON schema

## Files
- `/tmp/opencode_schema.json`

_Importance: 2 · Confidence: 1_
