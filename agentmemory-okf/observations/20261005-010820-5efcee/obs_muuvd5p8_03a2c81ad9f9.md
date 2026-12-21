---
type: CommandRun
title: Inspection of Hermes agent directory and macOS app binary
description: ~/.hermes/hermes-agent environment check
resource: agentmemory://observation/obs_muuvd5p8_03a2c81ad9f9
tags: ["gitfile", "macOS app bundle", "version marker", "commandrun"]
timestamp: 2026-10-05T06:29:07.482236+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 4
confidence: 1
---
# Summary

Terminal commands inspected ~/.hermes/hermes-agent to verify git state, macOS app bundle, running processes, and version marker. Results show .git is a text pointer, the Hermes binary is present but not running, and a small version file exists.

## Facts
- .git is an ASCII text file (gitfile pointer), not a real git directory
- .git/FETCH_HEAD does not exist
- Hermes macOS binary exists at apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes, 35152 bytes, dated Oct 5 01:26
- No Hermes/Electron app process is running; only python, uv, and llama-server processes from ~/.hermes/tools
- version marker file exists at apps/desktop/release/mac-arm64/version, 7 bytes

## Concepts
- gitfile
- macOS app bundle
- version marker

## Files
- `~/.hermes/hermes-agent/.git`
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/version`

_Importance: 4 · Confidence: 1_
