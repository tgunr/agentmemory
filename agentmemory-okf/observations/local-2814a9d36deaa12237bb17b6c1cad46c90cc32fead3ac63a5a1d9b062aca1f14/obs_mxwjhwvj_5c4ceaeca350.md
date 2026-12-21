---
type: CommandRun
title: himalaya email search fails due to unquoted subject query
description: post_tool_call hook output
resource: agentmemory://observation/obs_mxwjhwvj_5c4ceaeca350
tags: ["himalaya CLI", "email search query parsing", "subject filter syntax", "commandrun"]
timestamp: 2026-12-21T00:31:33.295971+00:00
source: agentmemory
session_id: local-2814a9d36deaa12237bb17b6c1cad46c90cc32fead3ac63a5a1d9b062aca1f14
importance: 3
confidence: 1
---
# Summary

A terminal command searched for emails in himalaya using a subject filter containing multiple words. The query parser rejected the subject because terms after the first word were not recognized as valid filter separators. Although the shell command exited with code 0, himalaya emitted a parse error to stdout, indicating the subject query needs proper quoting or escaping for multi-word searches.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope search --account default -s 10 subject "Sanoid/Syncoid Monitoring: Critical Issues"
- himalaya error: cannot parse search emails query `subject Sanoid/Syncoid Monitoring: Critical Issues` - found 'M' expected space between filters, `and`, `or`, or end of input
- Exit code: 0, status: ok, is_error: false, duration_ms: 1002, tool_call_id: call_62a6511895a802df7ec3a089
- Task ID: cron:4146a8cc1cca:af54b76aff3a49b6aaeff88ee9026a71
- Suggestion from himalaya: run with --log-level for more verbose logs

## Concepts
- himalaya CLI
- email search query parsing
- subject filter syntax

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
