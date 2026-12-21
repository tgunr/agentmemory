---
type: CommandRun
title: Himalaya envelope list rejects --folder argument
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_mxwkiv1h_b12c22543fe3
tags: ["CLI argument validation", "himalaya email client", "commandrun"]
timestamp: 2026-12-21T01:00:17.189680+00:00
source: agentmemory
session_id: local-3532813a88c1334014f274fbdfa6598e8d5bd122df50766ed4f8edb5651bb7b7
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using himalaya with the --folder INBOX flag, but the envelope list subcommand does not accept --folder. Himalaya returned a usage error stating the correct syntax is `himalaya envelope list --account <NAME>`, although the shell exit code was 0.

## Facts
- Command: cd /tmp; /opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 25 2>&1 | head -60
- Error: unexpected argument '--folder' found
- Correct usage: himalaya envelope list --account <NAME>
- Exit code: 0, duration: 1267 ms, cwd: /private/tmp

## Concepts
- CLI argument validation
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
