---
type: discovery
title: API keys exposed in macOS Notes app screenshot
description: computer_use vision capture of Notes window "API Keys – 48 notes"
resource: agentmemory://observation/obs_mt2xje5x_1b6c95504d5e
tags: ["API keys", "credential exposure", "secrets management", "macOS Notes", "discovery"]
timestamp: 2026-08-21T12:32:42.353296+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 9
confidence: 1
---
# Summary

A vision capture of the macOS Notes app revealed an "API Keys" folder with 48 notes. The selected note "KILO_API_KEY" contains multiple API keys/tokens and two email addresses, representing a credential exposure. Sensitive values were intentionally omitted from this record.

## Facts
- App: Notes on macOS, dark mode, three-pane layout
- Selected folder: "API Keys" containing 48 notes
- Selected note: "KILO_API_KEY", dated August 21, 2026 at 07:32
- Visible note titles include DeepSeek, Discord Token, ElevenLabs, GEMINI_API_KEY, GitHub Tokens, Groq, HuggingFace Token
- Email addresses visible: davec@mac.com and davec@polymicro.net
- Note content contains long alphanumeric API keys/tokens (values stripped)
- Screenshot saved to /Users/davec/.hermes/cache/images/computer_use_a7fb1d6ee5504cab85125bc5be588099.png

## Concepts
- API keys
- credential exposure
- secrets management
- macOS Notes

## Files
- `/Users/davec/.hermes/cache/images/computer_use_a7fb1d6ee5504cab85125bc5be588099.png`

_Importance: 9 · Confidence: 1_
