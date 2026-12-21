---
type: Search
title: Grep --apply-last usage in optimize.py
description: Locating flag docs, argparse wiring, and saved-suggestion handling
resource: agentmemory://observation/obs_mtkd1xi4_13b1cb634265
tags: ["argparse CLI flags", "cached suggestion replay", "MCP server enable set", "classifier bypass", "search"]
timestamp: 2026-09-02T17:19:06.453013+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 4
confidence: 1
---
# Summary

Grep confirmed how optimize.py implements the --apply-last flow: a store_true flag parsed alongside --last and --enable, routed through _load_last() to re-apply a cached suggestion. This maps the CLI surface used to persist and replay MCP server-set suggestions without re-running the classifier.

## Facts
- File searched: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
- Docstring lines 19-20: "python3 optimize.py --apply-last  # re-apply the saved suggestion" and "python3 optimize.py --last --modify # edit the saved set, then apply"
- Line 41 repeats usage: "python3 optimize.py --apply-last  # re-apply cached suggestion"
- Line 256: argparse defines --apply-last (action="store_true", help="Re-apply the saved suggestion")
- Line 257: --last (action="store_true", help="Show the saved suggestion and exit")
- Line 258: --enable takes nargs="*" to override the MCP server set and skip the classifier
- Lines 271-273: if args.last or args.apply_last, code calls _load_last() and aborts if no saved suggestion
- Line 332 prints a hint to use --apply-last to re-apply the saved suggestion; line 335 calls _interactive_choice()
- There is an "IMPORTANT (model guard)" note in the module docstring around line 22
- Command exit code 0

## Concepts
- argparse CLI flags
- cached suggestion replay
- MCP server enable set
- classifier bypass

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_
