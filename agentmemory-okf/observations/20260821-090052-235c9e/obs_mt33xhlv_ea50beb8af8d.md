---
type: FileRead
title: Read server.py slash-command routing and completion ranking (lines 13335+)
description: Reading /Users/davec/.hermes/hermes-agent/tui_gateway/server.py offset 13335, limit 200
resource: agentmemory://observation/obs_mt33xhlv_ea50beb8af8d
tags: ["slash command completion", "slash_fuzzy fuzzy_rank_slash_items", "skill provenance / sidecar usage counts", "pending input queue and command.dispatch routing", "TUI gateway subprocess architecture", "fileread"]
timestamp: 2026-08-21T15:31:37.693954+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

The read surfaced the TUI gateway's slash-command catalog, its pending-input routing fix, and the completion-ranking logic that orders skill completions by usage and origin. This matters because it defines how slash commands behave differently between CLI and TUI and how the completion menu prioritizes skills.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/server.py; read offset 13335, limit 200 (output truncated).
- A command table near line 13335 maps "/sessions" to "Switch between live TUI sessions" with category "TUI", followed by more entries ending around line 13336.
- _PENDING_INPUT_COMMANDS is a frozenset of slash commands that queue messages onto _pending_input in the CLI: retry, queue, q, steer, plan, goal, loop, proactive, moa, undo, learn, init, compress, compact.
- Rationale: in the TUI the slash worker subprocess has no reader for that queue, so slash.exec routes those commands to command.dispatch internally (handling them and returning a structured payload) instead of erroring out and relying on a client-side fallback. Issue reference #48848.
- _WORKER_BLOCKED_COMMANDS is a frozenset containing only "snapshot" and "snap".
- _skill_usage_lookup() builds (usage, origin) callables for the skill-command catalog by importing tools.skill_usage: _read_bundled_manifest_names, _read_hub_installed_names, activity_count, load_usage; usage(name) returns the skill's observed activity count (use + view + patch) and origin(name) returns "hub", "bundled", or "local" — the same classification /api/skills reports as provenance, where "local" is spelled "agent".
- _skill_usage_lookup reads sidecar files that are cheap and already parsed once per catalog build; any failure degrades to zero usage and "local" so a missing/corrupt sidecar can never break the catalog.
- _SLASH_COMPLETION_LIMIT = 30.
- _rank_slash_completions(items, usage, origin_of, *, browsing, score_of=None) ranks and bounds slash completions: registry commands keep their existing order, and only the skill block is reordered most-used first with A-Z within ties; an optional fuzzy scorer from tui_gateway.slash_fuzzy.fuzzy_rank_slash_items lets typed-query scores lead the skill sort so a name match beats a description match before usage breaks ties. The 30 limit is spent PER KIND rather than one flat truncation.

## Concepts
- slash command completion
- slash_fuzzy fuzzy_rank_slash_items
- skill provenance / sidecar usage counts
- pending input queue and command.dispatch routing
- TUI gateway subprocess architecture

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
