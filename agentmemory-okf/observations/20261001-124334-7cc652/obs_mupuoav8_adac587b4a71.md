---
type: CommandRun
title: pip install blocked by security scan
description: Attempt to install ezdxf, cairosvg, matplotlib in project venv
resource: agentmemory://observation/obs_mupuoav8_adac587b4a71
tags: ["pip install", "security scan / threat intelligence", "single-query mode", "commandrun"]
timestamp: 2026-10-01T18:10:56.895321+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

A pip install command for ezdxf, cairosvg, and matplotlib was blocked by a security scan because Tirith threat-intelligence lookups timed out and single-query mode does not permit unapproved dangerous commands. The error suggests enabling single-query mode approval in config.yaml to allow such commands.

## Facts
- Command: cd /Users/davec/Desktop/DXF/imgtagplus-fork && .venv/bin/pip install ezdxf cairosvg matplotlib 2>&1 | tail -5
- Exit code: -1, status: blocked
- Security scan (Tirith) could not complete threat-intelligence checks for ezdxf, cairosvg, matplotlib due to lookup deadline exhaustion
- Single-query mode blocks dangerous commands without user approval present
- Suggested fix: set approvals.single_query_mode: approve in config.yaml

## Concepts
- pip install
- security scan / threat intelligence
- single-query mode

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 5 · Confidence: 1_
