---
type: CommandRun
title: Inspect Hermes fallback config and TQ server process
description: Diagnostic check of root vs profile fallback settings and port 8000 server
resource: agentmemory://observation/obs_mupvf2xu_a00f0ef8d99d
tags: ["Hermes fallback providers", "TurboQuant server", "kilocode provider", "commandrun"]
timestamp: 2026-10-01T18:31:46.335696+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

Checked Hermes fallback configuration in both root and default profile locations, plus running processes for a TQ server. The root config has two active kilocode fallback providers while the profile-level fallback remains disabled. No TurboQuant server is currently running, so the port 8000 grep only returned unrelated system processes.

## Facts
- Root ~/.hermes/config.yaml defines active fallback_providers: poolside/laguna-s-2.1:free and stepfun/step-3.7-flash:free, both via kilocode provider
- Root config also contains stray trailing keys foo/bar/baz: hello world
- Profile ~/.hermes/profiles/default/config.yaml has fallback_model commented out (openrouter/anthropic/claude-sonnet-4)
- No turboquant/TQ/MLX server process found on port 8000; grep matches were unrelated system and Google Drive processes

## Concepts
- Hermes fallback providers
- TurboQuant server
- kilocode provider

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
