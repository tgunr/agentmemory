---
type: CommandRun
title: LaTeX engine check returned none found
description: System has no LaTeX engines installed
resource: agentmemory://observation/obs_mu077f5a_db7ffdc62d27
tags: ["LaTeX engine detection", "pdflatex", "xelatex", "lualatex", "commandrun"]
timestamp: 2026-09-13T19:19:43.723710+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 2
confidence: 1
---
# Summary

A terminal command was run to detect whether any LaTeX typesetting engines (pdflatex, xelatex, lualatex) are installed. The result was "none found", indicating no LaTeX compilation tooling is available on the current system.

## Facts
- Command checked for pdflatex, xelatex, and lualatex using `which`
- All three LaTeX engines were not found on the system
- Exit code was 0 with output "none found"

## Concepts
- LaTeX engine detection
- pdflatex
- xelatex
- lualatex

_Importance: 2 · Confidence: 1_
