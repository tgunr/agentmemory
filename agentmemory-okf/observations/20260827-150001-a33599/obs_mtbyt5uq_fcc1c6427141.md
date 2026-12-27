---
type: Search
title: grep for quick_commands in Hermes config
description: Searched ~/.hermes/ and skills dir for quick_commands references
resource: agentmemory://observation/obs_mtbyt5uq_fcc1c6427141
tags: ["Hermes Agent configuration", "quick_commands", "config.yaml backup", "search"]
timestamp: 2026-08-27T20:18:13.333163+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 5
confidence: 1
---
# Summary

Searched the Hermes agent directory tree for occurrences of "quick_commands" to locate where this configuration key is defined. The key appears in multiple config.yaml backup files around lines 612-653, and in binary state database backups, indicating quick_commands is a persistent configuration feature across Hermes versions/backups.

## Facts
- Command: grep -R -n "quick_commands" ~/.hermes/ ~/.hermes/skills/hermes-agent/ 2>/dev/null | head -40
- Found in /Users/davec/.hermes/config.yaml.corrupt.20260827-094143.bak at line 612
- Found in /Users/davec/.hermes/config.yaml.bak.20260822_071007 at line 649
- Found in /Users/davec/.hermes/config.yaml.bak.20260822_071054 at line 649
- Found in /Users/davec/.hermes/config.yaml.bak.1787624003 at line 653
- Binary matches in state.db.bak.titles.20260718_055051 and state.db.bak.prune.20260718_054750
- Also referenced in cache/terminal-output log and spillover chatcmpl file

## Concepts
- Hermes Agent configuration
- quick_commands
- config.yaml backup

## Files
- `/Users/davec/.hermes/config.yaml.corrupt.20260827-094143.bak`
- `/Users/davec/.hermes/config.yaml.bak.20260822_071007`
- `/Users/davec/.hermes/config.yaml.bak.20260822_071054`
- `/Users/davec/.hermes/config.yaml.bak.1787624003`
- `/Users/davec/.hermes/state.db.bak.titles.20260718_055051`
- `/Users/davec/.hermes/state.db.bak.prune.20260718_054750`

_Importance: 5 · Confidence: 1_
