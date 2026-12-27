---
type: CommandRun
title: Read slash_worker.py lines 108-130 showing ANSI strip logic
description: Inspected tui_gateway/slash_worker.py in hermes-agent repo
resource: agentmemory://observation/obs_mt4bnolc_7e1fa114a3c6
tags: ["ANSI escape stripping", "slash command worker", "command output sanitization", "commandrun"]
timestamp: 2026-08-22T11:55:43.293232+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 4
confidence: 1
---
# Summary

The agent inspected lines 108-130 of slash_worker.py, revealing the single choke point where command output is sanitized: stdout/stderr are captured into a buffer during cli.process_command(cmd), then ANSI escapes are stripped before returning plain text for desktop chat bubbles. The excerpt also shows the start of main() with argparse configured for a required --session-key.

## Facts
- Read lines 108-130 of /Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py via sed
- Code restores cli_mod._cprint after command processing, then strips ANSI escapes via tools.ansi_strip.strip_ansi
- Reason for stripping: desktop chat bubbles render plain text, not ANSI; Rich color output (e.g. /journey's own Console) would leak raw escape sequences
- The TUI opens /journey as an overlay, so that path never reaches this choke point
- main() function begins with argparse.ArgumentParser(add_help=False) and a required --session-key argument

## Concepts
- ANSI escape stripping
- slash command worker
- command output sanitization

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py`

_Importance: 4 · Confidence: 1_
