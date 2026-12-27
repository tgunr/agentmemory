---
type: CommandRun
title: Inspect hermes CLI config subcommands and set syntax
description: Checked binary location and available config operations
resource: agentmemory://observation/obs_mtbmpvar_88f6cbfc1d09
tags: ["Hermes Agent configuration", "CLI config management", "commandrun"]
timestamp: 2026-08-27T14:39:44.305180+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 2
confidence: 1
---
# Summary

Verified the hermes agent binary location via pyenv and enumerated its config management subcommands. The set subcommand uses dotted keys (e.g., model, terminal.backend) with an optional --force flag to bypass unknown-key warnings. This confirms the CLI interface before configuring Hermes Agent settings.

## Facts
- hermes binary resolves to /Users/davec/.pyenv/shims/hermes (pyenv shim)
- Config subcommands: show, edit, get, set, unset, path, env-path, check, migrate
- hermes config set accepts key and value positional args plus optional --force flag
- --force skips the unknown-key notice but still saves the value

## Concepts
- Hermes Agent configuration
- CLI config management

_Importance: 2 · Confidence: 1_
