---
type: CommandRun
title: AppleScript searched macOS Notes for API and Key notes
description: osascript executed against Notes application via terminal
resource: agentmemory://observation/obs_muf7t1d5_73a9a317b6cf
tags: ["AppleScript", "macOS Notes automation", "osascript", "credential storage", "API key management", "commandrun"]
timestamp: 2026-09-24T07:33:04.932550+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 5
confidence: 1
---
# Summary

An osascript command ran an AppleScript that queried the macOS Notes app for notes whose names contain "API" or "Key". The result exposed dozens of note titles referencing API keys and secrets across AI, cloud, and development services, suggesting the Notes app is used to track credential references. This matters because it reveals where sensitive key names are stored in plain-text note titles.

## Facts
- AppleScript told application "Notes" to iterate all notes and return names containing "API" or "Key"
- Query returned 46 matching note titles including duplicates
- Matches reference AI providers, cloud platforms, dev tools, and personal items across services such as OpenAI, Anthropic, Cloudflare, Atlassian, Groq, Gemini, Apple Recovery Key, and 1Password Secret Key
- Command exit code was 0 with no error output
- Output was piped through head -20 but returned a comma-separated list exceeding 20 entries

## Concepts
- AppleScript
- macOS Notes automation
- osascript
- credential storage
- API key management

_Importance: 5 · Confidence: 1_
