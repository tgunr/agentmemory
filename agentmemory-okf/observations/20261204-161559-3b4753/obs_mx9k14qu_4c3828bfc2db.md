---
type: CommandRun
title: DXF structural audit reveals ACAD_PROXY_OBJECT fixes in 10 files
description: Remote Python audit via SSH on pve.root using ezdxf
resource: agentmemory://observation/obs_mx9k14qu_4c3828bfc2db
tags: ["DXF structural audit", "ezdxf", "ACAD_PROXY_OBJECT", "VISUALSTYLE", "DICTIONARY", "commandrun"]
timestamp: 2026-12-04T22:27:47.910760+00:00
source: agentmemory
session_id: 20261204_161559_3b4753
importance: 5
confidence: 1
---
# Summary

A remote Python script audited DXF files using ezdxf and found 10 files with structural audit notes. All files had zero errors but 16 fixes each, consistently caused by invalid ACAD_PROXY_OBJECT types in ACAD_VISUALSTYLE dictionaries where VISUALSTYLE was expected. This indicates a recurring DXF import/conversion issue affecting visual style definitions across multiple panel files.

## Facts
- 10 files had DXF structural audit notes in /tmp/hermes-verify-panel-audit-dxf-results.json
- Each audited file showed 0 errors and 16 fixes
- All fixes were code '12': removed invalid type ACAD_PROXY_OBJECT from DICTIONARY(#2A)<ACAD_VISUALSTYLE>, expected type VISUALSTYLE
- Affected files include Art_Nouveau/1149.dxf and Geometric/1133.dxf, 1137.dxf, 1139.dxf, 1144.dxf, 1164.dxf
- Audit executed remotely via ssh pve.root with /opt/panelrender-venv/bin/python, timeout 120s

## Concepts
- DXF structural audit
- ezdxf
- ACAD_PROXY_OBJECT
- VISUALSTYLE
- DICTIONARY

## Files
- `/tmp/hermes-verify-panel-audit-dxf-results.json`
- `Art_Nouveau/1149.dxf`
- `Geometric/1133.dxf`
- `Geometric/1137.dxf`
- `Geometric/1139.dxf`
- `Geometric/1144.dxf`
- `Geometric/1164.dxf`

_Importance: 5 · Confidence: 1_
