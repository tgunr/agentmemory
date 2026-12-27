---
type: CommandRun
title: pip install blocked by Tirith security scan in single-query mode
description: Attempted to install ezdxf, cairosvg, matplotlib in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_mupunl3d_89b07f2b14e1
tags: ["pip package installation", "security scanning / threat intelligence", "single-query mode approval", "Tirith", "commandrun"]
timestamp: 2026-10-01T18:10:23.495135+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to silently install ezdxf, cairosvg, and matplotlib using pip in single-query mode, then verify imports. The security scan (Tirith) blocked execution because threat-intelligence lookups timed out for all packages and single-query mode cannot run without a user present to approve. The command did not install anything or run the import check.

## Facts
- Command: .venv/bin/pip install -q ezdxf cairosvg matplotlib followed by import verification
- Exit code: -1, status: blocked
- Block reason: Tirith could not complete threat-intelligence checks for ezdxf, cairosvg, matplotlib, and package '2' (deadline-exhausted lookups on deps.dev, ecosyste.ms, OSV)
- Single-query mode (-q) cannot run without a user present to approve; config.yaml setting approvals.single_query_mode: approve would allow it
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- No packages were installed and the import verification did not run

## Concepts
- pip package installation
- security scanning / threat intelligence
- single-query mode approval
- Tirith

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 5 · Confidence: 1_
