---
type: CommandRun
title: Hermes agent version check reveals v0.21.3
description: Located via pyenv shim at /Users/davec/.pyenv/shims/hermes
resource: agentmemory://observation/obs_mu9ihdr7_cdf688aa054b
tags: ["Hermes agent", "version detection", "pyenv shims", "bash wrapper", "commandrun"]
timestamp: 2026-09-20T07:45:19.839175+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

The terminal command located the hermes executable via pyenv shims and printed its version. Hermes Agent v0.21.3 is installed at /Users/davec/.hermes/hermes-agent, with the shim acting as a bash wrapper that delegates to the real installation.

## Facts
- hermes binary resolved to /Users/davec/.pyenv/shims/hermes
- Hermes Agent v0.21.3 (2026.9.14) · upstream 01382698
- Install directory: /Users/davec/.hermes/hermes-agent
- hermes entry point is a bash script with #!/usr/bin/env bash and set -e

## Concepts
- Hermes agent
- version detection
- pyenv shims
- bash wrapper

## Files
- `/Users/davec/.pyenv/shims/hermes`
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
