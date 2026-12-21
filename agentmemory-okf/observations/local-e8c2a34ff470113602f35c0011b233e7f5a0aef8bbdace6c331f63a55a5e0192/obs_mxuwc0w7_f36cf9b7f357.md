---
type: discovery
title: PopClip Hermes extensions inspected via terminal
description: Enumerated installed Ask Hermes extension and downloaded Hermes extension bundle
resource: agentmemory://observation/obs_mxuwc0w7_f36cf9b7f357
tags: ["PopClip extension", "Hermes Agent", "Config.plist", "PopClip snippet shell script", "discovery"]
timestamp: 2026-12-19T20:55:21.223867+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 5
confidence: 1
---
# Summary

A terminal command listed and printed the contents of two PopClip extensions related to Hermes Agent: the installed Ask Hermes extension and a downloaded Hermes extension from the user's Downloads folder. This reveals how selected text is sent to Hermes via PopClip snippets and documents the structure of both extension bundles.

## Facts
- Installed extension at /Users/davec/Library/Application Support/PopClip/Extensions/@com.hermes.popclip.extension.ask-hermes.popclipext contains only Config.plist
- Ask Hermes Config.plist uses identifier com.hermes.popclip.extension.ask-hermes and runs a one-shot shell script invoking hermes -z "$POPCLIP_TEXT"
- Ask Hermes script resolves the Hermes binary from $HOME/.hermes/hermes-agent/venv/bin/hermes, $HOME/.pyenv/shims/hermes, or PATH
- Downloaded bundle /Users/davec/Downloads/Hermes.popclipext contains Config.plist, hermes.js, lib/, and README.md
- Hermes Config.plist uses identifier com.davec.popclip.hermes, icon symbol:paperplane, network entitlement, and connection options

## Concepts
- PopClip extension
- Hermes Agent
- Config.plist
- PopClip snippet shell script

## Files
- `/Users/davec/Library/Application Support/PopClip/Extensions/@com.hermes.popclip.extension.ask-hermes.popclipext/Config.plist`
- `/Users/davec/Downloads/Hermes.popclipext/Config.plist`
- `/Users/davec/Downloads/Hermes.popclipext/hermes.js`

_Importance: 5 · Confidence: 1_
