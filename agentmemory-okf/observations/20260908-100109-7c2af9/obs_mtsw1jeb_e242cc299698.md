---
type: discovery
title: Hermes Agent Memory Installation and Status Commands
description: Researching how to verify Hermes Agent memory status and configuration
resource: agentmemory://observation/obs_mtsw1jeb_e242cc299698
tags: ["Hermes Agent memory", "persistent memory", "memory provider", "config.yaml", "discovery"]
timestamp: 2026-09-08T16:32:50.283382+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 5
confidence: 1
---
# Summary

The search results provide specific commands and configuration paths for managing Hermes Agent memory. This allows for verifying if memory is correctly installed, identifying which provider is active, and troubleshooting missing context or drift issues.

## Facts
- Commands to check status: `hermes memory status`, `hermes profile show`, and `/status` within a session.
- Memory files (built-in) are stored in ~/.hermes/memories/.
- External providers (e.g., Mem0, Honcho, RetainDB) are configured via the `memory.provider` key in `~/.hermes/config.yaml`.
- Only one external provider can be active at a time, but it is additive to the core MEMORY.md and USER.md files.
- Troubleshooting includes checking pip dependencies, credentials, and config.yaml entries.

## Concepts
- Hermes Agent memory
- persistent memory
- memory provider
- config.yaml

## Files
- `~/.hermes/memories/`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
