---
type: Error
title: Hermes config patch applied but YAML still invalid
description: Provider normalized, but fallback_providers cleanup left a dangling list item under providers
resource: agentmemory://observation/obs_mtkc6upl_a425b38a942a
tags: ["Hermes config", "YAML parsing", "provider configuration", "fallback providers", "llamacpp", "error"]
timestamp: 2026-09-02T16:54:56.501135+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 6
confidence: 1
---
# Summary

The config repair normalized the llamacpp provider key but did not fully remove the malformed fallback provider entry. The remaining indented list item makes the YAML invalid, so Hermes configuration still needs cleanup before it can load.

## Facts
- Remote command patched /home/davec/.hermes/config.yaml on pve.local.
- Replaced "provider: custom:llamacpp" with "provider: llamacpp".
- Attempted to remove top-level fallback_providers and its list entries.
- Removal only skipped unindented "- " lines, leaving indented list items in place.
- YAML validation failed with ParserError: expected block end, but found '-' at line 9, column 3.
- Current config has providers.llamacpp followed by dangling "  - provider: opencode-free" and "    model: hy3-free".

## Concepts
- Hermes config
- YAML parsing
- provider configuration
- fallback providers
- llamacpp

## Files
- `/home/davec/.hermes/config.yaml`
- `/tmp/fix_hermes_config.py`

_Importance: 6 · Confidence: 1_
