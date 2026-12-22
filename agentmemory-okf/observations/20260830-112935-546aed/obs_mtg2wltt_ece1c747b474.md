---
type: file_edit
title: Fix Obsidian wiki-link targets in backfill_graph.py
description: Patch to /tmp/backfill_graph.py link-generation loop
resource: agentmemory://observation/obs_mtg2wltt_ece1c747b474
tags: ["Obsidian wiki links", "note graph backfill", "path extension stripping", "pseudo-target filtering", "file_edit"]
timestamp: 2026-08-30T17:23:57.180527+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

The backfill script was writing links that included the .md extension, which Obsidian does not resolve in wiki-link targets. The patch strips the extension and filters out placeholder targets before emitting note links, improving link reliability in generated notes.

## Facts
- In /tmp/backfill_graph.py, the Linked Notes section now strips a trailing .md from tpath before building wiki links, since Obsidian resolves [[rel/path/no-ext|Label]] without the extension.
- Entries whose target starts with "memory:" or contains a double quote or "$" are skipped as non-resolvable pseudo-targets (e.g., relation to_name values that are not real paths).
- The display label still uses os.path.splitext(os.path.basename(tpath))[0], and lines are appended as "- [[{rel}|{disp}]] — {label}" between START and END markers.
- Patch applied successfully with lint status ok; modified file /tmp/backfill_graph.py.

## Concepts
- Obsidian wiki links
- note graph backfill
- path extension stripping
- pseudo-target filtering

## Files
- `/tmp/backfill_graph.py`

_Importance: 5 · Confidence: 1_
