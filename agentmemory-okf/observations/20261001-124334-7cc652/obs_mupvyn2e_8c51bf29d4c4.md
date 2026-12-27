---
type: FileRead
title: Read imgtagplus CLI argument definitions and main dispatch
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py lines 258-365
resource: agentmemory://observation/obs_mupvyn2e_8c51bf29d4c4
tags: ["argparse CLI argument parsing", "interactive TUI vs headless CLI dispatch", "imgtagplus", "fileread"]
timestamp: 2026-10-01T18:46:58.817431+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read the CLI argument registration block and the main() entry point of imgtagplus/cli.py. The code shows how the tool splits between an interactive TUI/menu mode (default when no args are given) and a traditional headless CLI mode when explicit flags are provided. This is essential context for understanding how tagging operations are invoked and configured.

## Facts
- Model/tagging args: --model-id (default clip), -t/--threshold (default 0.25), -n/--max-tags (default 20), --model-dir
- Execution args: --overwrite, -s/--silent, -c/--continue-on-error, --input-timeout (default 30)
- Logging/TUI args: -l/--log-file, --no-tui
- main() checks for interactive flags; if none present, launches Textual TUI via imgtagplus.tui.launch_tui or falls back to run_interactive_menu()
- Interactive mode respects IMGTAGPLUS_NO_TUI env var and --no-tui flag; KeyboardInterrupt prints "Exiting..."
- Explicit non-interactive flags bypass the menu and use build_parser() / parser.parse_args(argv) for headless tagging

## Concepts
- argparse CLI argument parsing
- interactive TUI vs headless CLI dispatch
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
