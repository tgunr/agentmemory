---
type: discovery
title: Read project documentation and structure
description: Exploration of the App Builder workspace via AGENTS.md
resource: agentmemory://observation/obs_mxoqibae_b043ac222207
tags: ["sandbox environment", "live preview proxy", "triage workflow", "skill-based development", "discovery"]
timestamp: 2026-12-15T13:25:39.878053+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 7
confidence: 1
---
# Summary

The agent examined the AGENTS.md file and the directory structure to understand the operational constraints and development workflow of the sandbox. This established the rules for triage, tool usage, and how to present the application to the user via the preview proxy.

## Facts
- The workspace is an isolated Linux sandbox located at /Volumes/www/html/only.
- The project follows a specific "App Builder sandbox contract" defined in AGENTS.md.
- The preview proxy serves content from 0.0.0.0:8080 for the user's live preview.
- Key directory structure includes: server, src, migrations, scripts, and public.
- The agent must consult .grok/skills/ and .grok/references/ before building.

## Concepts
- sandbox environment
- live preview proxy
- triage workflow
- skill-based development

## Files
- `/Volumes/www/html/only/AGENTS.md`

_Importance: 7 · Confidence: 1_
