---
type: CommandRun
title: Inspect PopClip Ask Hermes extension config
description: Read Config.plist on davec@mini.local via SSH
resource: agentmemory://observation/obs_mxyk020b_941f4f3992dd
tags: ["PopClip extension", "Config.plist", "bash shell script", "Hermes Agent CLI", "SSH remote file inspection", "one-shot CLI mode", "commandrun"]
timestamp: 2026-12-22T10:21:12.107299+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 3
confidence: 1
---
# Summary

Inspected the installed PopClip "Ask Hermes" extension on davec@mini.local by listing its extension directory and reading the first 40 lines of Config.plist. The config shows a bash action that locates a hermes executable and passes selected PopClip text via -z. This confirms the extension is present and defines its runtime executable lookup behavior.

## Facts
- Remote SSH command to davec@mini.local used timeout 10 and BatchMode=yes; it listed the PopClip extension directory and printed the first 40 lines of Config.plist; the command exited 0.
- The extension directory contained only Config.plist aside from . and ..
- Config.plist defines PopClip extension "Ask Hermes" with identifier com.hermes.popclip.extension.ask-hermes and description "Send the selected text to Hermes Agent as a prompt and show the reply."; Required Software Version is 4151.
- The single action "Ask Hermes" uses /bin/bash and resolves a hermes binary by checking $HOME/.hermes/hermes-agent/venv/bin/hermes, $HOME/.pyenv/shims/hermes, then command -v hermes.
- If no executable is found, the script prints "Hermes not found. Install Hermes Agent or add it to PATH." and exits 0.
- When found, it runs the hermes executable with -z and POPCLIP_TEXT as the prompt, redirecting stderr to /dev/null so only the final reply is printed; -z is described as one-shot final reply in a fresh session.

## Concepts
- PopClip extension
- Config.plist
- bash shell script
- Hermes Agent CLI
- SSH remote file inspection
- one-shot CLI mode

## Files
- `~/Library/Application Support/PopClip/Extensions/@com.hermes.popclip.extension.ask-hermes.popclipext/Config.plist`

_Importance: 3 · Confidence: 1_
