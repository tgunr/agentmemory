---
type: CommandRun
title: Hermes CLI and desktop command environment check
description: Checked host identity, installed Hermes version, and desktop subcommand options
resource: agentmemory://observation/obs_muo0myzr_c99ef3b26393
tags: ["Hermes Agent", "Electron desktop app", "macOS TCC signing", "local models UI", "commandrun"]
timestamp: 2026-09-30T11:22:20.196265+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

The environment is a git-based Hermes Agent installation on a Mac named Mini. The desktop subcommand exposes build, launch, source, local-model, and macOS TCC signing options for the Electron desktop app.

## Facts
- Host is Mini.local / Mini
- Hermes CLI is /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes
- Hermes Agent v0.21.5+4909.g1885b3b.dirty (2026.9.24), upstream f42f579c, local 1885b3b5 with 4 carried commits
- Install directory is /Users/davec/.hermes/hermes-agent; install method is git; Python 3.14.7; OpenAI SDK 2.24.0
- `hermes desktop` defaults to installing workspace Node dependencies, building the current OS unpacked Electron app, then launching it
- Desktop supports `--source`, `--build-only`, `--skip-build`, `--local`, `--force-build`, `--fake-boot`, `--ignore-existing`, `--hermes-root`, `--cwd`, `--setup-tcc-identity`, `--identity`, and `--close-preview`

## Concepts
- Hermes Agent
- Electron desktop app
- macOS TCC signing
- local models UI

_Importance: 3 · Confidence: 1_
