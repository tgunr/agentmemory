---
type: CommandRun
title: Inspect SOUL.md profiles and prompt loader behavior
description: Terminal check of Hermes SOUL files and which SOUL the build loads
resource: agentmemory://observation/obs_muwekhem_f01bb4240a40
tags: ["Hermes agent SOUL.md", "profile SOUL files", "prompt_builder.py", "HERMES_HOME", "context injection scanning", "distribution-owned config", "commandrun"]
timestamp: 2026-10-06T08:14:28.123471+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 6
confidence: 1
---
# Summary

The terminal inspection enumerated all Hermes SOUL files and their timestamps, then checked prompt_builder.py to determine how the build selects SOUL.md. The key result is that SOUL loading is HERMES_HOME or override based, with profile-resolution caveats and different trust handling for user-authored versus distribution-owned files.

## Facts
- /Users/davec/.hermes/SOUL.md is 2292 bytes, modified Oct 6 03:00.
- Profile SOUL files found: ai 692 bytes Jul 4 07:52; cc 7261 bytes Jun 21 15:02; default 1003 bytes Oct 6 03:08 mode 600; designer 279 bytes Sep 28 07:26; ollama 689 bytes Jul 24 04:46; systems 1723 bytes Aug 4 14:56; worker 1003 bytes Oct 6 03:08 mode 600.
- The backup search listed only existing SOUL.md files; no separate backup in ~/.hermes/cache/scratch or /tmp was shown.
- /Users/davec/.hermes/hermes-agent/agent/prompt_builder.py loads SOUL.md from HERMES_HOME or a home_override at lines 1602-1644; line 1617 builds soul_path as the chosen home plus SOUL.md.
- The loader has a ContextVar fallback to the launch home that can read the wrong profile's SOUL.md, noted as issue #50233.
- SOUL.md in the user's own HERMES_HOME is treated as user_authored: injection matches are WARNED and the file still loads; distribution-owned SOUL.md from profile install is not user-authored and requires an approval gate.

## Concepts
- Hermes agent SOUL.md
- profile SOUL files
- prompt_builder.py
- HERMES_HOME
- context injection scanning
- distribution-owned config

## Files
- `/Users/davec/.hermes/SOUL.md`
- `/Users/davec/.hermes/profiles/ai/SOUL.md`
- `/Users/davec/.hermes/profiles/cc/SOUL.md`
- `/Users/davec/.hermes/profiles/default/SOUL.md`
- `/Users/davec/.hermes/profiles/designer/SOUL.md`
- `/Users/davec/.hermes/profiles/ollama/SOUL.md`
- `/Users/davec/.hermes/profiles/systems/SOUL.md`
- `/Users/davec/.hermes/profiles/worker/SOUL.md`
- `/Users/davec/.hermes/hermes-agent/agent/prompt_builder.py`

_Importance: 6 · Confidence: 1_
