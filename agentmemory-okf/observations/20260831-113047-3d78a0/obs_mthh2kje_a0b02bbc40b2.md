---
type: discovery
title: Skill Definition: hermes-browser-use-key
description: Instructions for configuring Browser Use cloud browser in Hermes
resource: agentmemory://observation/obs_mthh2kje_a0b02bbc40b2
tags: ["Hermes plugin configuration", "environment variable management", "apple-mcp", "browser-use", "Apple Notes integration", "discovery"]
timestamp: 2026-08-31T16:48:16.245703+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

The user viewed the documentation for the `hermes-browser-use-key` skill. This skill provides a safe, idempotent workflow for retrieving a Browser Use API key from Apple Notes and injecting it into the Hermes environment configuration.

## Facts
- The `browser-browser-use` plugin is bundled at `~/.hermes/hermes-agent/plugins/browser/browser_use/`.
- Requires `BROWSER_USE_API_KEY` stored in `~/.hermes/.env` via `get_secret`.
- Changes to `.env` require a `hermes restart` to take effect.
- The key should be retrieved from Apple Notes using `apple-mcp` (search for "BROWSER_USE_API_KEY").
- Do not hand-edit `~/.hermes/config.yaml`; use `.env` for keys.
- `hermes plugins doctor` has a known bug reporting missing bundled plugins; use `hermes plugins list` instead.

## Concepts
- Hermes plugin configuration
- environment variable management
- apple-mcp
- browser-use
- Apple Notes integration

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/.env`
- `~/.hermes/hermes-agent/plugins/browser/browser_use/`

_Importance: 5 · Confidence: 1_
