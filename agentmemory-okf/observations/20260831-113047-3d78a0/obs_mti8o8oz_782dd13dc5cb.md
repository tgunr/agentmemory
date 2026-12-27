---
type: CommandRun
title: Inspected OKF bundle adapter scripts for render functions
description: Searched claude_to_okf.py and grok_to_okf.py for render/write/to_md/bundle/.md references
resource: agentmemory://observation/obs_mti8o8oz_782dd13dc5cb
tags: ["OKF v0.1 bundle adapter", "deterministic Markdown export", "Claude.ai data export", "Grok data export", "commandrun"]
timestamp: 2026-09-01T05:40:56.960399+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

Grep results confirm both adapter scripts convert data exports into OKF v0.1 Markdown bundles under ~/data/consolidated-okf/bundle/, with Claude using claude__ prefix and Grok using grok__ prefix. The render functions are the primary entry points for document generation.

## Facts
- claude_to_okf.py defines render_conversation(conv) at line 111 and render_project(pj) at line 183
- claude_to_okf.py outputs .md files named claude__{cid}.md and claude__project-{pid}.md to ~/data/consolidated-okf/bundle/
- grok_to_okf.py defines render(conv, project_names) at line 114
- grok_to_okf.py outputs .md files named grok__{cid}.md to ~/data/consolidated-okf/bundle/
- Both scripts are idempotent with deterministic filenames; DEFAULT_OUT is ~/data/consolidated-okf/bundle

## Concepts
- OKF v0.1 bundle adapter
- deterministic Markdown export
- Claude.ai data export
- Grok data export

## Files
- `~/.hermes/scripts/claude_to_okf.py`
- `~/.hermes/scripts/grok_to_okf.py`

_Importance: 5 · Confidence: 1_
