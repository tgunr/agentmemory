---
type: CommandRun
title: Explored Apple Shortcuts CLI for Siri integration
description: Ran `shortcuts list` and `shortcuts help` to inspect available shortcuts and CLI subcommands
resource: agentmemory://observation/obs_mwzeujmq_c88217a56e4c
tags: ["Apple Shortcuts CLI", "Siri integration", "com.apple.siri.VoiceShortcuts", "commandrun"]
timestamp: 2026-11-27T20:05:00.770538+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 4
confidence: 1
---
# Summary

The agent explored the `shortcuts` command-line utility to determine how to create Siri-invocable Apple Shortcuts. It listed existing shortcuts (10 found) and confirmed CLI support for run, list, view, and sign subcommands, establishing a practical path for Siri integration rather than fighting Voice Control's opaque storage.

## Facts
- Command executed: `shortcuts list 2>/dev/null | head -10` followed by `shortcuts help 2>/dev/null | head -20`
- Existing shortcuts include: Secure Safari, Message Pal Chat, Ask Pal Chat, New Shortcut, Quick Dictation to Clipboard, AFF Favorite, Add DMC2, Summarize Ollama, Safari [Title](URL), Open in Fork
- `shortcuts` CLI subcommands: run, list, view, sign
- Exit code 0, no error; approach is to create Apple Shortcuts invocable by Siri instead of using Voice Control storage

## Concepts
- Apple Shortcuts CLI
- Siri integration
- com.apple.siri.VoiceShortcuts

_Importance: 4 · Confidence: 1_
