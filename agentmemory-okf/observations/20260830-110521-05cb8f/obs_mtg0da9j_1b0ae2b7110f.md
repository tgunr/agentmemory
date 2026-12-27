---
type: CommandRun
title: Inspected am.py CLI subcommands and structure
description: Terminal command listing subcommand definitions and --help output
resource: agentmemory://observation/obs_mtg0da9j_1b0ae2b7110f
tags: ["CLI subcommand architecture", "argparse subparsers dispatch", "Hermes AM memory system", "commandrun"]
timestamp: 2026-08-30T16:12:56.499233+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

A terminal command inspected ~/.hermes/scripts/am.py by grepping for function definitions, subparser registrations, and command-dispatch logic, then printed the script's --help. This revealed the AM CLI's five subcommands (search, status, remember, recall, grep), with recall aliased to search, and the argparse-based dispatch pattern used in main().

## Facts
- File: ~/.hermes/scripts/am.py
- Functions: load_secret(), _post(), _get(), _as_text(), _snippet(), cmd_search(), cmd_status(), cmd_grep(), cmd_remember(), main()
- Subcommands registered via argparse: search, status, remember, recall, grep
- recall is an alias for search
- search: search past conversations + memory; status: AM service health + index counts; remember: push a note into AM; grep: dump a past session by its id (Kilo UUID or Hermes id)
- main() uses add_subparsers(dest="cmd") and dispatches via if args.cmd == checks
- Exit code 0; help output confirmed all five subcommands

## Concepts
- CLI subcommand architecture
- argparse subparsers dispatch
- Hermes AM memory system

## Files
- `~/.hermes/scripts/am.py`

_Importance: 4 · Confidence: 1_
