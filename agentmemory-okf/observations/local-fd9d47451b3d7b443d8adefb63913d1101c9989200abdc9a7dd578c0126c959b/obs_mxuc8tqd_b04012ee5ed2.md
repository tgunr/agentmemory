---
type: CommandRun
title: Verified agentmemory-mcp process env vars and secret hash
description: Post-tool-call hook output from terminal inspection
resource: agentmemory://observation/obs_mxuc8tqd_b04012ee5ed2
tags: ["agentmemory-mcp", "environment variable inspection", "secret hash verification", "commandrun"]
timestamp: 2026-12-19T11:32:59.653875+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command inspected running agentmemory-mcp processes to confirm their AGENTMEMORY_URL and AGENTMEMORY_SECRET environment variables. All 8 processes point to http://10.1.2.1:3111, but the secret hash did not match the expected value, indicating a potential configuration drift. The command ran successfully under an auto-approved policy.

## Facts
- 8 agentmemory-mcp processes have AGENTMEMORY_URL set to http://10.1.2.1:3111 (with default fallback)
- AGENTMEMORY_SECRET hash: actual 6da365d9a3e22e62, expected 5d4db978dd02ed23 (mismatch)
- Command was flagged for script execution via -c flag and auto-approved by saved 'always' approval
- Command exit code: 0, duration: 863ms, no error

## Concepts
- agentmemory-mcp
- environment variable inspection
- secret hash verification

## Files
- `/opt/homebrew/bin/agentmemory-mcp`

_Importance: 5 · Confidence: 1_
