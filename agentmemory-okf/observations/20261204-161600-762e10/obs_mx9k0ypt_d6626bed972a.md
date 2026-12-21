---
type: CommandRun
title: Check Python dependencies on pve.local for SVG panel audit
description: SSH probe testing svgpathtools, lxml, and cairosvg availability on remote host
resource: agentmemory://observation/obs_mx9k0ypt_d6626bed972a
tags: ["Python package availability check", "SSH remote execution", "SVG parsing libraries", "panel audit", "commandrun"]
timestamp: 2026-12-04T22:27:40.097052+00:00
source: agentmemory
session_id: 20261204_161600_762e10
importance: 2
confidence: 1
---
# Summary

A dependency probe was run over SSH against the remote host pve.local to determine what SVG/HTML parsing libraries are available for a panel audit task. Only lxml is present; svgpathtools and cairosvg are missing, so any SVG-path or rasterization-based workflow would need alternative handling or installation.

## Facts
- Command executed via ssh pve.local with PYTHONPATH=/tmp/hermes-verify-panel-audit-deps
- svgpathtools is not installed on pve.local (output: "svgpathtools no")
- lxml is installed on pve.local (output: "lxml yes")
- cairosvg is not installed on pve.local (output: "cairosvg no")
- Command exited with code 0 and status ok; workdir was /Volumes/www

## Concepts
- Python package availability check
- SSH remote execution
- SVG parsing libraries
- panel audit

_Importance: 2 · Confidence: 1_
