---
type: CommandRun
title: himalaya email search query parse error
description: Terminal command failed to parse search query due to flag placement
resource: agentmemory://observation/obs_my1bzvdx_85cfab6b3615
tags: ["himalaya", "CLI email client", "command-line argument parsing", "email search query", "commandrun"]
timestamp: 2026-12-24T09:00:25.125799+00:00
source: agentmemory
session_id: local-7f067bb65a060b0c223ea3fd0fbbe43cec1b1e9fd62c8deeb43879105f1b09b5
importance: 4
confidence: 1
---
# Summary

A terminal command using himalaya to search Gmail inbox failed because the -o json output flag was placed after positional search arguments, causing himalaya to interpret it as part of the search query. The parser rejected the -o token, expecting a space between filters or end of input. Although the shell command returned exit code 0, himalaya emitted a parse error instead of JSON results.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail -m INBOX -s 3 after 2026-12-23 -o json
- himalaya error: cannot parse search emails query `after 2026-12-23 -o json`
- Parser reported at query:1:18: found '-' expected space between filters, `and`, `or`, or end of input
- Shell exit code was 0 despite himalaya printing error to stdout
- Tool: terminal, task_id: cron:4146a8cc1cca:28be76d11e1a48c596a83195b5e008bb

## Concepts
- himalaya
- CLI email client
- command-line argument parsing
- email search query

_Importance: 4 · Confidence: 1_
