---
type: CommandRun
title: Inspected PopClip installed extensions and old Ask Hermes config
description: SSH query on mini.local showed ask-hermes absent from installed extensions while its old Config.plist remains
resource: agentmemory://observation/obs_mxyk16hv_efaf80c25b0a
tags: ["PopClip", "macOS extension", "plist", "ask-hermes", "hermes CLI", "commandrun"]
timestamp: 2026-12-22T10:22:04.579015+00:00
source: agentmemory
session_id: run_8136b8bef64e4e91adacec24aaa609fe
importance: 4
confidence: 1
---
# Summary

The query confirmed that PopClip currently has Notes, DevDocs, and Terminal installed, but not Ask Hermes. The old Ask Hermes configuration still exists on disk and documents how the previous extension invoked the Hermes CLI in one-shot mode.

## Facts
- Extensions.plist lists 3 installed and enabled extensions: Notes, DevDocs, and Terminal.
- Ask Hermes (com.hermes.popclip.extension.ask-hermes) is not listed in Installed Extensions.
- Old Ask Hermes Config.plist remains at ~/Library/Application Support/PopClip/Extensions/@com.hermes.popclip.extension.ask-hermes.popclipext/Config.plist.
- The old config defines an Ask Hermes action using /bin/bash and Required Software Version 4151.
- Its shell script resolves the hermes binary from ~/.hermes/hermes-agent/venv/bin/hermes, ~/.pyenv/shims/hermes, or PATH, then runs hermes -z "$POPCLIP_TEXT" with stderr discarded.

## Concepts
- PopClip
- macOS extension
- plist
- ask-hermes
- hermes CLI

## Files
- `~/Library/Application Support/PopClip/Extensions/Extensions.plist`
- `~/Library/Application Support/PopClip/Extensions/@com.hermes.popclip.extension.ask-hermes.popclipext/Config.plist`

_Importance: 4 · Confidence: 1_
