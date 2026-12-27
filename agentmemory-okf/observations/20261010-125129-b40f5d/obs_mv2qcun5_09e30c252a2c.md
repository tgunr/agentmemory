---
type: CommandRun
title: Checked running Hermes audio helper process
description: Terminal process inspection via ps -p 26632
resource: agentmemory://observation/obs_mv2qcun5_09e30c252a2c
tags: ["process inspection", "Chromium helper process", "audio service", "macOS arm64", "commandrun"]
timestamp: 2026-10-10T18:31:04.477506+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 2
confidence: 1
---
# Summary

The terminal command inspected process 26632 with ps and returned a running macOS Hermes Helper audio-service utility process under parent PID 92819. This confirms the helper process is active and provides its executable path and launch parameters.

## Facts
- Process 26632 is a child of PID 92819.
- The executable is /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Frameworks/Hermes Helper.app/Contents/MacOS/Hermes Helper.
- The command line includes --type=utility, --utility-sub-type=audio.mojom.AudioService, --lang=en-US, --service-sandbox-type=audio, and --message-loop-type-ui.
- It uses --user-data-dir=/Users/davec/Library/Application Support/Hermes and media schemes hermes-media for standard, secure, fetch, and streaming.
- The ps command exited with code 0 and no error output.

## Concepts
- process inspection
- Chromium helper process
- audio service
- macOS arm64

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Frameworks/Hermes Helper.app/Contents/MacOS/Hermes Helper`

_Importance: 2 · Confidence: 1_
