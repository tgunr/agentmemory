---
type: FileRead
title: Read slash completion handler in methods_complete.py
description: Offset 330, limit 120 of tui_gateway/methods_complete.py
resource: agentmemory://observation/obs_mtf7z2dn_01931f77f7c2
tags: ["slash command completion", "TUI gateway", "prompt_toolkit", "fuzzy ranking", "skill commands and bundles", "fileread"]
timestamp: 2026-08-30T02:58:03.848124+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

Read the slash command completion method that powers the TUI's inline `/` menu. It builds completion items from skill commands and bundles, converts display/meta FormattedText to plain strings to avoid Ink row-layout truncation, ranks items with description-aware fuzzy scoring at the command-token stage, and tags each item as "skill" or "command".

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_complete.py
- Function `_` decorated with @method("complete.slash") starts at line 330
- Returns empty items if text does not start with "/"
- Uses SlashCommandCompleter from hermes_cli.commands with get_skill_commands() and get_skill_bundles() providers
- Converts prompt_toolkit FormattedText to plain strings via to_plain_text for TUI CompletionItem contract
- Categorizes completions as "skill" or "command" based on membership in skill_names set
- Applies fuzzy ranking via tui_gateway.slash_fuzzy (fuzzy_rank_slash_items, normalize_slash_search_query) when text has no space and length > 1
- Comment notes not sniffing ⚡/▣ meta glyphs, which are display text only

## Concepts
- slash command completion
- TUI gateway
- prompt_toolkit
- fuzzy ranking
- skill commands and bundles

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_complete.py`

_Importance: 5 · Confidence: 1_
