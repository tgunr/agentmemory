---
type: FileRead
title: Read SOUL.md loading logic from prompt_builder.py
description: Lines 1601-1660 of agent/prompt_builder.py in hermes-agent
resource: agentmemory://observation/obs_muwdyubu_bdf12fcf751c
tags: ["SOUL.md loading", "profile home override", "distribution manifest scanning", "prompt builder", "context file reading", "fileread"]
timestamp: 2026-10-06T07:57:38.439503+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 4
confidence: 1
---
# Summary

Read lines 1601-1660 of agent/prompt_builder.py, revealing the load_soul_md function that reads SOUL.md from the Hermes home directory. The function uses home_override to avoid cross-profile contamination, strips legacy Bot Mode protocol, checks distribution manifests for ownership, and applies threat scanning and truncation. Related helpers _read_context_file and _context_section were also captured.

## Facts
- Function load_soul_md(context_length, home_override) loads SOUL.md from HERMES_HOME (identity slot #1)
- home_override pins profile home to prevent reading wrong profile's SOUL.md when HERMES_HOME ContextVar is lost (references #50233, #86313)
- Strips legacy Bot Mode protocol from SOUL.md content using tools.bot_mode_probe.strip_legacy_protocol
- Checks hermes_cli.profile_distribution.read_manifest to determine if SOUL.md is user-authored; fails closed on unparseable manifests
- Calls _truncate_content and _scan_context_content with user_authored flag before returning
- Helper functions _read_context_file and _context_section are also defined in this range
- File path: /Users/davec/.hermes/hermes-agent/agent/prompt_builder.py

## Concepts
- SOUL.md loading
- profile home override
- distribution manifest scanning
- prompt builder
- context file reading

## Files
- `/Users/davec/.hermes/hermes-agent/agent/prompt_builder.py`

_Importance: 4 · Confidence: 1_
