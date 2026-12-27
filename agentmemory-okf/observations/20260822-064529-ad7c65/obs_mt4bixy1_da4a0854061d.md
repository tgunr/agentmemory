---
type: CommandRun
title: Inspect cli.py imports and CLI entrypoint usage
description: Read first 60 lines of /Users/davec/.hermes/hermes-agent/cli.py to map imports and startup options
resource: agentmemory://observation/obs_mt4bixy1_da4a0854061d
tags: ["Python CLI entrypoint", "hermes_cli mixin architecture", "bootstrap-first import / UTF-8 stdio", "prompt_toolkit FileHistory", "commandrun"]
timestamp: 2026-08-22T11:52:02.134205+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 2
confidence: 1
---
# Summary

The command inspected the top of the Hermes agent CLI entry point to understand its import structure and startup flags. It revealed a bootstrap-first import pattern for UTF-8 stdio plus a modular hermes_cli mixin architecture for config fallback, agent setup, commands, and billing. This is useful context for editing or extending the CLI without breaking its initialization order.

## Facts
- cli.py documents usage: `python cli.py` for interactive mode with all tools; `python cli.py --toolsets web,terminal` for specific toolsets; `python cli.py --skills hermes-agent-dev,github-auth`; `python cli.py --list-tools` to list tools and exit.
- Line 15 comment states hermes_bootstrap must be the very first import for UTF-8 stdio; it is imported at line 18 (`import hermes_bootstrap  # noqa: F401`).
- Stdlib imports include logging, copy, os, shutil, sys, json, re, concurrent.futures, base64, atexit, errno, tempfile, time, uuid, textwrap, collections.deque, urllib.parse (unquote, urlparse), contextlib.contextmanager, pathlib.Path, datetime.datetime, typing (List, Dict, Any, Optional, Mapping).
- Local package imports include hermes_cli.fallback_config.get_fallback_chain, hermes_cli.cli_agent_setup_mixin.CLIAgentSetupMixin, hermes_cli.cli_commands_mixin.CLICommandsMixin, hermes_cli.cli_billing_mixin.CLIBillingMixin, agent.interrupt_compat.request_hard_interrupt, and prompt_toolkit.history.FileHistory.

## Concepts
- Python CLI entrypoint
- hermes_cli mixin architecture
- bootstrap-first import / UTF-8 stdio
- prompt_toolkit FileHistory

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 2 · Confidence: 1_
