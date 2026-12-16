---
type: discovery
title: Skill Discovery: hermes-profile-debugging
description: Diagnostic protocol for Hermes session-identity mismatches
resource: agentmemory://observation/obs_msaj38un_791e8a2d05ac
tags: ["session-identity", "TTY binding", "profile override", "tui_gateway", "discovery"]
timestamp: 2026-08-01T15:30:41.343382+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 5
confidence: 1
---
# Summary

The agent discovered the 'hermes-profile-debugging' skill, which provides a structured workflow for diagnosing why a Hermes session might be using the wrong profile, directory, or configuration. This is critical for troubleshooting environments with multiple TUI instances where TTY bindings might mismatch user expectations.

## Facts
- Hermes session identity is determined by the HERMES_HOME environment variable.
- CWD is resolved per-profile via ~/.hermes/profiles/<name>/config.yaml or globally via ~/.hermes/config.yaml.
- Multi-instance issues occur because terminal windows (TTYs) are bound to specific tui_gateway.entry backends.
- The active profile can be tracked via ~/.hermes/active_profile.

## Concepts
- session-identity
- TTY binding
- profile override
- tui_gateway

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/<name>/config.yaml`
- `~/.hermes/active_profile`
- `scripts/profile_diag.sh`

_Importance: 5 · Confidence: 1_
