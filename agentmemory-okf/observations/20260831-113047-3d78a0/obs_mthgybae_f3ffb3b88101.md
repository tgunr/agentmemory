---
type: discovery
title: API keys found in macOS Notes app
description: Terminal grep of note names revealed multiple secret-named notes
resource: agentmemory://observation/obs_mthgybae_f3ffb3b88101
tags: ["API key storage", "secrets management", "credential discovery", "macOS Notes", "discovery"]
timestamp: 2026-08-31T16:44:57.634231+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 7
confidence: 1
---
# Summary

A terminal command queried the macOS Notes app and filtered note names for API key and secret patterns. The result exposed numerous notes whose names directly reference API keys (ABACUS_API_KEY, OPENCODE_API_KEY, OPENAI_API_KEY, etc.), indicating credentials may be stored in plaintext note titles within the Notes application. This is a security-relevant discovery of potential secret material.

## Facts
- Command searched macOS Notes app for note names matching abacus|api|key|secret
- Found notes include ABACUS_API_KEY, OPENCODE_API_KEY, OPENAI_API_KEY, CLOUDFLARE_API_KEY, REDMINE_API_KEY, GROQ_API_KEY, CIVITAI_API_KEY, FIREWORKS_API_KEY, FAL_API_KEY, BROWSER_USE_API_KEY, KILO_API_KEY, DOCMOST_API_KEY, VA Key
- Exit code 0, output contained 14 distinct note names related to API keys/secrets

## Concepts
- API key storage
- secrets management
- credential discovery
- macOS Notes

## Files
- `/System/Applications/Notes.app`

_Importance: 7 · Confidence: 1_
