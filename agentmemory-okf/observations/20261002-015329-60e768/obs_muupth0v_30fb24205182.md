---
type: discovery
title: No stable Python alias exists in Hermes tools; only dated builds present
description: Verified raw stdlib-only imports across 7 Hermes scripts
resource: agentmemory://observation/obs_muupth0v_30fb24205182
tags: ["Python toolchain version management", "Hermes tool configuration", "AST import analysis", "discovery"]
timestamp: 2026-10-05T03:53:50.957024+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

A shell command checked whether a STABLE alias points at the Hermes Python toolchain and found only dated build directories, meaning consumers must pin exact versions. A Python AST scan then verified each of the 7 load-bearing scripts in ~/.hermes/config.yaml imports exclusively from the standard library, confirming zero external package dependencies.

## Facts
- /Users/davec/.hermes/tools/ contains only version-stamped directories; no current/python/stable/default symlinks or real dirs exist
- Python build present: python-3.14.7+202****0901-darwin-arm64
- Other tools present: agent-browser-0.26.0, chromium-1208, cua-driver-0.21.0, ffmpeg-9.0.1, llamacpp-metal-10964, node-26.7.0, npm-12.0.2, ripgrep-15.2.0, tirith-0.4.2, uv-0.12.3 (all darwin-arm64)
- 7 scripts audited via ~/.hermes/config.yaml: action, am, classify, session-merge, session-move, session-transfer, token-audit
- All 7 scripts import only Python standard library modules; no third-party dependencies

## Concepts
- Python toolchain version management
- Hermes tool configuration
- AST import analysis

## Files
- `/Users/davec/.hermes/tools/`
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
