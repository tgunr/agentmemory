---
type: file_write
title: mini-suspend.sh script written to free RAM on mini.local
description: Wrote bash script that quits GUI/background apps except Hermes/Finder/iTerm2, stops Ollama server, leaves model servers running
resource: agentmemory://observation/obs_mta688ti_e030efa01805
tags: ["bash script", "macOS automation", "osascript", "RAM management", "Ollama server", "file_write"]
timestamp: 2026-08-26T14:10:21.987247+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

Wrote a macOS bash script that suspends foreground and background applications to free RAM on mini.local while working remotely. It uses osascript to enumerate and quit apps, protects Hermes/Finder/iTerm2, stops Ollama server processes, and intentionally leaves background model servers (TurboQuant-MLX, MacMLX) running. A companion /mini-restore is expected to bring apps back.

## Facts
- Path: /Users/davec/.hermes/scripts/mini-suspend.sh
- Bytes written: 5016; directories created: true; verified: true
- Script refuses to run on hosts that don't match *mini*
- Protected apps: Hermes, Finder, iTerm2
- Background apps quit list includes Google Drive, CleanShot X, ScreenFloat, Dropzone 5, PopClip, Paletro, Supercharge, Typinator, Hazel, Raycast, Paste
- Ollama server PIDs are stopped; Hermes gateway integration is skipped; TurboQuant/MacMLX model servers are left running
- Supports --dry-run flag to print plan without changes
- State file: $HOME/.hermes/mini-suspend-state.txt
- Warning: file was previously read with offset/limit pagination (partial view)

## Concepts
- bash script
- macOS automation
- osascript
- RAM management
- Ollama server

## Files
- `/Users/davec/.hermes/scripts/mini-suspend.sh`

_Importance: 5 · Confidence: 1_
