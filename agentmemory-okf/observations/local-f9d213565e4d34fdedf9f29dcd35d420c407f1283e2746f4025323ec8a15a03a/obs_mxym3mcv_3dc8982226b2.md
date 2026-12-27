---
type: CommandRun
title: Inspect Google plugin and credentials layout
description: Explored Google Gemini plugin metadata and credential files
resource: agentmemory://observation/obs_mxym3mcv_3dc8982226b2
tags: ["Google Gemini plugin", "Hermes Agent", "credentials", "commandrun"]
timestamp: 2026-12-22T11:19:57.679353+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 3
confidence: 1
---
# Summary

Ran a batch of shell commands to inspect the Google Gemini plugin installation, its README and plugin.yaml, and nearby credential files. Confirmed plugin metadata and documented auth flows; remaining directory/grep output was truncated in the tool result.

## Facts
- Google plugin installed at ~/.hermes/plugins/google, version 1.2.0, kind model-provider, requires Hermes >=0.23.6
- README documents two auth options: Google AI Ultra plan (google-ai-ultra) and Gemini API key (gemini)
- Commands also listed ~/.hermes/google* and credential directories and grepped for youtube references; output was truncated

## Concepts
- Google Gemini plugin
- Hermes Agent
- credentials

## Files
- `~/.hermes/plugins/google/README.md`
- `~/.hermes/plugins/google/plugin.yaml`

_Importance: 3 · Confidence: 1_
