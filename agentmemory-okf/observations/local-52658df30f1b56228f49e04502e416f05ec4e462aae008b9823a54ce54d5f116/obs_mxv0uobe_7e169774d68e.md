---
type: CommandRun
title: Grep of Hermes config and memories for calendar/google/location references
description: Terminal command searched ~/.hermes/config.yaml and ~/.hermes/memories
resource: agentmemory://observation/obs_mxv0uobe_7e169774d68e
tags: ["Hermes config.yaml", "apple-mcp integration", "google_chat platform", "memory files MEMORY.md USER.md", "Carlton Texas location context", "commandrun"]
timestamp: 2026-12-19T23:01:49.850229+00:00
source: agentmemory
session_id: local-52658df30f1b56228f49e04502e416f05ec4e462aae008b9823a54ce54d5f116
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched Hermes configuration and memory files for calendar, caldav, ical, apple-mcp, google, and Houston/Carlton/Texas/location references. The search revealed google_chat and apple-mcp configuration in config.yaml, plus memory files documenting iCloud/Gmail email accounts and a Carlton Crafted Google Business Profile tied to davec@carltontc.com. This establishes the Hermes setup includes Google and Apple MCP integrations with location context in Carlton, Texas.

## Facts
- Command ran with exit code 0 and no error, duration 141ms
- config.yaml line 429 references google_chat, line 471-473 references apple-mcp with '@dhravya/apple-mcp@latest'
- config.yaml line 713 contains replace instruction about Hermes app rendering Markdown on phone/computer screens
- config.yaml lines 799-800 list google_chat-platform and google_meet; line 844 lists google; line 1254 lists google
- ~/.hermes/memories contains MEMORY.md, MEMORY.md.lock, USER.md, USER.md.lock
- MEMORY.md notes himalaya envelope commands for default=iCloud (davec@mac.com) and gmail=davec@carltontc.com; polymicro.net app pw dead
- MEMORY.md mentions Carlton Crafted Google Business Profile: davec@carltontc.com; 2FA prompt goes to iPad Pro via YouTube app

## Concepts
- Hermes config.yaml
- apple-mcp integration
- google_chat platform
- memory files MEMORY.md USER.md
- Carlton Texas location context

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/memories/MEMORY.md`
- `~/.hermes/memories/USER.md`

_Importance: 5 · Confidence: 1_
