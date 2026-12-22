---
type: CommandRun
title: Inspected projects.py CLI structure and command handlers
description: Inspected a 591-line Python project registry script to map its functions and argparse commands
resource: agentmemory://observation/obs_mtd85z3r_5419a977ccb9
tags: ["Python argparse CLI", "project registry", "CLI subcommand dispatch", "session linking", "commandrun"]
timestamp: 2026-08-28T17:27:53.844396+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 4
confidence: 1
---
# Summary

The terminal inspection mapped the structure of a Hermes project registry CLI written in Python. It identified the dispatch functions, argparse subcommands, and the session linking commands, which is useful for understanding or modifying the tool's behavior.

## Facts
- File is /Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py and contains 591 lines.
- Imports argparse at line 41 and defines build_parser() at line 548 with main() starting at line 581.
- Command handlers include cmd_list (174), cmd_show (195), cmd_create (212), cmd_update (269), cmd_move (304), cmd_tree (358), cmd_delete (395), cmd_archive (408), cmd_restore (418), cmd_note (428), cmd_notes (440), cmd_switch (451), cmd_detect (467), cmd_stats (491), cmd_export (508), cmd_link_session (516), and cmd_unlink_session (534).
- argparse subcommands are list, show, create, update, delete, archive, restore, note, notes, switch, detect, stats, export, move, tree, link-session, and unlink-session.
- link-session accepts name, session_id, and optional note; unlink-session accepts name and session_id.
- The grep also searched for HERMES_SESSION, state.db, and state_db references, but no matching lines appeared in the returned output.

## Concepts
- Python argparse CLI
- project registry
- CLI subcommand dispatch
- session linking

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 4 · Confidence: 1_
