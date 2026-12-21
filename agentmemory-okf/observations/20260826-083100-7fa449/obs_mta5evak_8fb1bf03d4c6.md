---
type: CommandRun
title: Top processes by resident set size (RSS)
description: macOS ps command listing top 30 processes sorted by memory usage
resource: agentmemory://observation/obs_mta5evak_8fb1bf03d4c6
tags: ["process memory monitoring", "RSS resident set size", "ps command", "macOS", "miniconda Python", "Node.js runtime", "commandrun"]
timestamp: 2026-08-26T13:47:31.433992+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 2
confidence: 1
---
# Summary

A macOS process listing was run to inspect resident memory usage across the system. The top consumers are a miniconda Python 3.13 process, WebKit, mediaanalysisd, Finder, and the Hermes node runtime, indicating these are the primary memory users at that moment.

## Facts
- Command used: ps -eo pid,comm,rss,command sorted by RSS descending, top 30, formatted with awk.
- Highest RSS: PID 31753, /opt/homebrew/Caskroom/miniconda/base/bin/python3.13 at 537.3 MB.
- Other high consumers: PID 84517 com.apple.WebKit.WebContent.xpc 246.5 MB; PID 43056 mediaanalysisd 198.9 MB; PID 89376 Finder 145.6 MB; PID 41570 /Users/davec/.hermes/node/bin/node 112.9 MB; PID 84237 Google application 103.4 MB.
- Additional notable processes: python3.13 PID 41641 95.2 MB; iTerm2 PID 40455 85.0 MB; pyenv Python 3.13.2 PID 76129 82.8 MB; ollama PID 41112 43.2 MB.
- Command exited with code 0 and no error output.

## Concepts
- process memory monitoring
- RSS resident set size
- ps command
- macOS
- miniconda Python
- Node.js runtime

_Importance: 2 · Confidence: 1_
