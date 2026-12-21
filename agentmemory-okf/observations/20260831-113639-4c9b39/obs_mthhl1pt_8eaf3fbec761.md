---
type: file_write
title: Created Grok export to OKF v0.1 adapter script
description: Python utility converting Grok data export conversations into per-conversation markdown bundle files
resource: agentmemory://observation/obs_mthhl1pt_8eaf3fbec761
tags: ["OKF v0.1 bundle", "Grok data export adapter", "MongoDB extended JSON timestamps", "idempotent markdown generation", "Python argparse CLI", "file_write"]
timestamp: 2026-08-31T17:02:38.313323+00:00
source: agentmemory
session_id: 20260831_113639_4c9b39
importance: 6
confidence: 1
---
# Summary

Created a reusable adapter that transforms a Grok data export into OKF v0.1 markdown conversations, saving the new script in the Hermes scripts directory. The implementation resolves the backend JSON from either a zip or extracted folder, reconstructs message threads from response path data, and writes deterministic per-conversation files for safe repeated runs. Its utility lies in normalizing an opaque export into a structured, reviewable bundle.

## Facts
- Wrote 8492 bytes to /Users/davec/.hermes/scripts/grok_to_okf.py; lint status ok, verified true, dirs created true.
- Script reads a Grok export zip or an extracted directory containing prod-grok-backend.json, extracting zips to a temporary directory and searching directories recursively for the backend file.
- Handles the schema where prod-grok-backend.json has conversations, projects, tasks, media_posts, and each conversation has metadata plus a responses array with message, sender, create_time, parent_response_id, children, and path fields.
- Response timestamps use Mongo extended JSON {"$date":{"$numberLong":"ms"}} or sometimes ISO strings; conversation create_time is ISO.
- Reconstructs the linear thread from the leaf_response_id path list plus the leaf, falling back to a parent-walk from root nodes when the path is unavailable.
- Writes one markdown file per conversation with prefix grok__ into ~/data/consolidated-okf/bundle (DEFAULT_OUT), using deterministic names grok__<conversation-id>.md for idempotent re-runs.
- CLI exposes --dry-run, --limit N, and --out DIR alongside the zip or directory input argument.

## Concepts
- OKF v0.1 bundle
- Grok data export adapter
- MongoDB extended JSON timestamps
- idempotent markdown generation
- Python argparse CLI

## Files
- `/Users/davec/.hermes/scripts/grok_to_okf.py`

_Importance: 6 · Confidence: 1_
