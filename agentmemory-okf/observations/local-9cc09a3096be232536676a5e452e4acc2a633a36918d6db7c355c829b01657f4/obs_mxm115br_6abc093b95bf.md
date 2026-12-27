---
type: CommandRun
title: Headless Chrome screenshot command segfaulted
description: Terminal attempt to capture carltoncrafted.com crashed with signal 11
resource: agentmemory://observation/obs_mxm115br_6abc093b95bf
tags: ["headless Chrome", "segmentation fault", "terminal command", "screenshot automation", "commandrun"]
timestamp: 2026-12-13T15:56:56.247904+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

A terminal command tried to capture a headless Chrome screenshot of carltoncrafted.com, but Chrome crashed with a segmentation fault (signal 11) before writing the output file. The source PNG was also missing, and although the shell reported exit code 0, neither h_a.png nor h_b.png existed after execution.

## Facts
- Tool: terminal; command attempted headless Chrome screenshot of https://carltoncrafted.com/?v=5
- Chrome binary path: /Applications/Google Chrome.app/Contents/MacOS/Google Chrome
- Source file /tmp/atomm/h_a.png did not exist (output: "no file")
- Chrome process crashed with "Segmentation fault: 11" on macOS
- Output file /tmp/atomm/h_b.png was not created (output: "no file b")
- Command returned exit_code 0 despite crash due to redirected stderr and fallback echoes
- Duration: 869ms; status: ok; is_error: false

## Concepts
- headless Chrome
- segmentation fault
- terminal command
- screenshot automation

## Files
- `/tmp/atomm/h_a.png`
- `/tmp/atomm/h_b.png`
- `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`

_Importance: 5 · Confidence: 1_
