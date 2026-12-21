---
type: CommandRun
title: Explored himalaya envelope and folder CLI help
description: Ran himalaya help commands to learn mail folder and envelope operations
resource: agentmemory://observation/obs_mts57uug_9d2327d205ca
tags: ["himalaya CLI", "mail envelope management", "mailbox/folder operations", "CLI help discovery", "commandrun"]
timestamp: 2026-09-08T04:01:55.426082+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_230052
importance: 2
confidence: 1
---
# Summary

The agent inspected himalaya command help to understand available envelope and folder operations. This establishes the CLI surface for later mail management tasks without changing any state.

## Facts
- himalaya envelope supports list, thread, and help subcommands for managing envelopes/messages.
- himalaya folder supports add/create, list, expunge, purge, delete, and help for mailboxes/folders.
- Global options include -c/--config, -o/--output with plain or json (default plain), --debug, and --trace.
- The config option can be overridden via -c/--config or HIMALAYA_CONFIG, with multiple paths merged.
- The command completed with exit code 0 and returned help text only.

## Concepts
- himalaya CLI
- mail envelope management
- mailbox/folder operations
- CLI help discovery

_Importance: 2 · Confidence: 1_
