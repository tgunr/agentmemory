---
type: CommandRun
title: Listed Himalaya config and Hermes scratch cache contents
description: Ran terminal command to inspect ~/.config/himalaya/ and ~/.hermes/cache/scratch/
resource: agentmemory://observation/obs_mxwt3cju_3a757d6d2a0c
tags: ["terminal command", "file listing", "config inspection", "himalaya", "hermes cache", "commandrun"]
timestamp: 2026-12-21T05:00:09.930298+00:00
source: agentmemory
session_id: local-715e281d1d1f07d6f2fee558a2067f39086af1f7eb0539d706a42a7a01b68041
importance: 3
confidence: 1
---
# Summary

A terminal command successfully listed the contents of the Himalaya configuration directory and the Hermes cache scratch directory. The inspection revealed Himalaya email client config files along with backup, and Hermes scratch cache files including JSON and TXT logs. No errors occurred; the command completed with exit code 0.

## Facts
- Command: ls -la ~/.config/himalaya/ 2>/dev/null; ls ~/.hermes/cache/scratch/ 2>/dev/null | head -50
- Exit code: 0, no error, duration 118 ms
- ~/.config/himalaya/ contains config.toml (1601 bytes) and config.toml.bak-20261214-125212 (501 bytes)
- ~/.hermes/cache/scratch/ contains categorize-voice.log, d.json, d.txt, g.json, g.txt
- Task ID: cron:4146a8cc1cca:6ed585e85cde42cca6e8393e5f9f86f6

## Concepts
- terminal command
- file listing
- config inspection
- himalaya
- hermes cache

## Files
- `~/.config/himalaya/config.toml`
- `~/.config/himalaya/config.toml.bak-20261214-125212`
- `~/.hermes/cache/scratch/categorize-voice.log`
- `~/.hermes/cache/scratch/d.json`
- `~/.hermes/cache/scratch/d.txt`
- `~/.hermes/cache/scratch/g.json`
- `~/.hermes/cache/scratch/g.txt`

_Importance: 3 · Confidence: 1_
