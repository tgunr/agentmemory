---
type: FileRead
title: Read projects.py lines 652-665
description: Hermes project registry CLI: project listing and CD output logic
resource: agentmemory://observation/obs_mtda8rop_a30ed1d0ef81
tags: ["Python argparse CLI", "project registry", "machine-parseable output marker", "AGENTS.md discovery", "fileread"]
timestamp: 2026-08-28T18:26:03.429393+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 2
confidence: 1
---
# Summary

The read covered the end of a helper that displays project context and suggests changing into a project directory. The logic includes an optional no-cd mode and emits a CD: marker for machine parsing, which matters for agent workflow integration.

## Facts
- Read /Users/davec/.hermes/skills/productivity/projects/scripts/projects.py with offset 652 and limit 14; file has 708 total lines and is 29702 bytes.
- Lines 652-661 show that after resolving a project path, the script checks for Path(path) / "AGENTS.md" and prints an AGENTS.md availability notice if it exists.
- If args.no_cd is true, it prints that cd is suppressed; otherwise it prints "-> cd {path}" and a machine-parseable marker "CD: {path}" so the calling agent can change directory.
- At line 664, build_parser() defines an argparse.ArgumentParser with prog="projects" and description "Hermes project registry manager".

## Concepts
- Python argparse CLI
- project registry
- machine-parseable output marker
- AGENTS.md discovery

## Files
- `/Users/davec/.hermes/skills/productivity/projects/scripts/projects.py`

_Importance: 2 · Confidence: 1_
