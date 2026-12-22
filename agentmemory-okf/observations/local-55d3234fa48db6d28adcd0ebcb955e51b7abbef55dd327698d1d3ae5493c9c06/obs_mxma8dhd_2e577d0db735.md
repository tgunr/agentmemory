---
type: discovery
title: Skill view: apple-notes documentation
description: Viewing apple-notes skill for Apple Notes editing via osascript
resource: agentmemory://observation/obs_mxma8dhd_2e577d0db735
tags: ["Apple Notes editing via osascript", "apple-mcp read-only notes API", "RTFD body HTML property", "discovery"]
timestamp: 2026-12-13T20:14:29.953246+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 3
confidence: 1
---
# Summary

The agent viewed the apple-notes skill documentation, which explains how to read and edit Apple Notes. Reading is done via the read-only apple-mcp tool (search/list/create), while editing requires osascript because apple-mcp cannot modify notes. The documentation warns that the plaintext property is read-only and silently fails, so edits must target the body HTML property and be verified by re-searching.

## Facts
- Skill "apple-notes" v1.0.0 by Hermes Agent, MIT license; tags: apple, notes, mcp, credentials, osascript; related skill: mcp-server-relocation
- apple-mcp notes tool is read-only: supports search, list, create; cannot edit or delete notes
- Editing Apple Notes requires osascript/AppleScript; must edit the body (HTML) property, not plaintext (plaintext is read-only and silently fails)
- Notes are RTFD; match notes by exact `name of n`; verified examples: KILO_API_KEY, HUGGINGFACE_TOKENS, HuggingFace Token
- Verify edits by re-running apple-mcp search and confirming only the target note changed
- apple-mcp create can hit transient AppleEvent timeouts (-2700); search before retrying
- computer_use on Notes is unreliable for editing; prefer osascript, use computer_use only for read-only browsing
- HuggingFace token validation: curl to huggingface.co/api/whoami-v2 with Authorization Bearer; 200 valid, 401 dead

## Concepts
- Apple Notes editing via osascript
- apple-mcp read-only notes API
- RTFD body HTML property

## Files
- `references/osascript-templates.md`

_Importance: 3 · Confidence: 1_
