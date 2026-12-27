---
type: CommandRun
title: Checked Hermes tools summary and hook service references
description: Non-interactive Hermes invocation failed; hook grep found no service-name references
resource: agentmemory://observation/obs_mxz27jef_867245f7cd45
tags: ["Hermes CLI", "hook references", "interactive terminal", "commandrun"]
timestamp: 2026-12-22T18:50:54.327680+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 2
confidence: 1
---
# Summary

The command attempted to summarize Hermes tools and search hook files for references to several MCP services and integrations. Hermes refused the non-interactive invocation, and no hook files matched the searched service names.

## Facts
- `hermes tools --summary` failed because it requires an interactive terminal.
- The subsequent grep for MCP and service names across `hooks/` returned no matching files.
- The combined command completed with exit code 0.

## Concepts
- Hermes CLI
- hook references
- interactive terminal

_Importance: 2 · Confidence: 1_
