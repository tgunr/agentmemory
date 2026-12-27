---
type: CommandRun
title: Checked Pandoc and LaTeX engine availability
description: Post-tool call environment check on macOS
resource: agentmemory://observation/obs_mu5p9ddz_000bed634b70
tags: ["Pandoc", "LaTeX", "Lua scripting", "commandrun"]
timestamp: 2026-09-17T15:43:58.724544+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 2
confidence: 1
---
# Summary

The terminal command verified the installed Pandoc version and its Lua scripting support, then checked for common LaTeX PDF engines. No LaTeX engine paths were found, which may limit direct PDF generation through Pandoc unless another engine or installation is available.

## Facts
- Pandoc 3.11 is installed at /opt/homebrew/bin/pandoc
- Pandoc features include +server and +lua
- Pandoc scripting engine is Lua 5.4
- The which command returned no paths for xelatex, pdflatex, or lualatex
- Command exit code was 0

## Concepts
- Pandoc
- LaTeX
- Lua scripting

_Importance: 2 · Confidence: 1_
