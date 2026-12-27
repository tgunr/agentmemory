---
type: FileRead
title: Viewed apple-notes skill documentation
description: Skill for editing Apple Notes via osascript; apple-mcp is read-only
resource: agentmemory://observation/obs_my1e1nke_551069e63c0f
tags: ["Apple Notes editing", "osascript", "RTFD body property", "apple-mcp read-only", "fileread"]
timestamp: 2026-12-24T09:57:47.534368+00:00
source: agentmemory
session_id: local-56eaaf28171b6bf5f647ccbdb08bcfc24907f57dce6630f8badb7927a29256c3
importance: 5
confidence: 1
---
# Summary

The apple-notes skill was loaded to understand how to read and edit Apple Notes. It documents that apple-mcp is read-only and osascript is the only write path, with a critical pitfall that plaintext is read-only and body (HTML) must be edited instead. Includes verification, pitfalls, and token validation guidance.

## Facts
- Skill "apple-notes" v1.0.0 by Hermes Agent (MIT); tags: apple, notes, mcp, credentials, osascript; related skill: mcp-server-relocation
- apple-mcp notes tool is read-only (operations: search, list, create) — cannot edit or delete notes
- Editing requires AppleScript via osascript, writing a .applescript file and running osascript /tmp/x.applescript
- CRITICAL: Notes are RTFD; setting the plaintext property is read-only and silently fails — always edit the body (HTML) property
- Scripts must return the list of notes actually changed to confirm the if branch fired (empty return = no match)
- Match notes by exact name (e.g. "KILO_API_KEY", "HUGGINGFACE_TOKENS", "HuggingFace Token"); iterate every note and guard each branch in a try
- computer_use on Notes is unreliable for editing — SOM tree does not expose note body or search field; typing risks contaminating unrelated notes
- apple-mcp create can hit transient AppleScript AEvent timeouts (-2700); search to confirm before retrying
- Stale duplicate notes exist (e.g. old "HuggingFace Token" flagged replaced by "HUGGINGFACE_TOKENS"); edit current note, ask before deleting stale ones
- HuggingFace token validation: curl -s -o /dev/null -w "%{http_code}" -H "Authorization: Bearer <TOK>" https://huggingface.co/api/whoami-v2 (200=valid, 401=dead)
- Content was truncated in output; full skill includes references/osascript-templates.md for ready-to-adapt scripts

## Concepts
- Apple Notes editing
- osascript
- RTFD body property
- apple-mcp read-only

## Files
- `references/osascript-templates.md`

_Importance: 5 · Confidence: 1_
