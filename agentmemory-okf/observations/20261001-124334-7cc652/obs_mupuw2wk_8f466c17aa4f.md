---
type: CommandRun
title: Python package verification blocked by security scan
description: Terminal command to check ezdxf/matplotlib versions was blocked
resource: agentmemory://observation/obs_mupuw2wk_8f466c17aa4f
tags: ["Tirith security scan", "command blocking", "python package verification", "ezdxf", "matplotlib", "commandrun"]
timestamp: 2026-10-01T18:16:59.825681+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

A terminal command to verify installed Python packages (ezdxf, matplotlib, drawing addon) was blocked by Tirith's security scanner because the nested executable body could not be fully resolved. The block prevents potential hidden destructive commands in single-query mode without explicit user approval. An alternative approach is needed to avoid this command or adjust config.yaml approvals.

## Facts
- Command attempted: python3 -c importing ezdxf, matplotlib, ezdxf.addons.drawing to print versions
- Python binary path: /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3
- Exit code: -1
- Blocked by Tirith security scan with HIGH severity
- Reason: nested executable body could not be resolved; destructive command may be hidden beyond bounded nested-shell depth
- Single-query mode runs without user approval; config suggestion: approvals.single_query_mode: approve in config.yaml

## Concepts
- Tirith security scan
- command blocking
- python package verification
- ezdxf
- matplotlib

## Files
- `/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3`

_Importance: 4 · Confidence: 1_
