---
type: Error
title: Terminal command rejected due to backgrounding syntax
description: post_tool_call hook, terminal tool
resource: agentmemory://observation/obs_mvauqltj_4d1e67de0532
tags: ["terminal backgrounding", "shell function", "process management", "Kilo.app startup testing", "error"]
timestamp: 2026-10-16T10:55:54.101283+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 4
confidence: 1
---
# Summary

A terminal command was rejected because it contained background process syntax ('&'). The command defined a shell function to launch Kilo.app twice with different shell environments (zsh-default and sh-fallback), monitor application logs, and quit the app after detection of startup markers. The tool requires background=true for such operations instead of inline '&'.

## Facts
- Command attempted to run Kilo.app with zsh-default and sh-fallback shell environments from /tmp/kilox
- Command used shell function with '&' backgrounding syntax which is not allowed in foreground terminal calls
- Tool returned exit_code -1 with status error
- Error message instructs to re-send without '&' using terminal(command=<cmd>, background=true) with notify_on_complete=true
- Intended to capture log lines matching New application session, version=0, Configuring protocols, Preparing features, ready. Ready from ~/Library/Logs/Kilo/main.log
- Script also references /tmp/kilox/newlog and /Applications/Kilo.app/Contents/MacOS/Kilo

## Concepts
- terminal backgrounding
- shell function
- process management
- Kilo.app startup testing

## Files
- `/tmp/kilox`
- `/tmp/kilox/newlog`
- `~/Library/Logs/Kilo/main.log`
- `/Applications/Kilo.app/Contents/MacOS/Kilo`

_Importance: 4 · Confidence: 1_
