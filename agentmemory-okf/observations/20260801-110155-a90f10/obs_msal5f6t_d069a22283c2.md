---
type: CommandRun
title: Inspect Hermes config providers
description: Ran Python snippet to print config structure and provider entries
resource: agentmemory://observation/obs_msal5f6t_d069a22283c2
tags: ["config inspection", "provider configuration", "commandrun"]
timestamp: 2026-08-01T16:28:21.881836+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

A diagnostic command queried the loaded Hermes configuration to verify provider state. The config has one configured provider, apple-fm, and no custom providers.

## Facts
- Command executed in /Volumes/AI/hermes-agent with project venv activated.
- config.load_config() returned top-level keys including model, providers, fallback_providers, auxiliary, display, and others.
- providers is a dict with length 1.
- The only provider name present is apple-fm.
- custom_providers is None.

## Concepts
- config inspection
- provider configuration

## Files
- `hermes_cli/config.py`

_Importance: 4 · Confidence: 1_
