---
type: CommandRun
title: Himalaya CLI Help Discovery
description: Exploring 'himalaya message' subcommand functionality
resource: agentmemory://observation/obs_mxou26p5_94bec6115d82
tags: ["CLI help", "email protocols", "himalaya cli", "RFC 5322", "commandrun"]
timestamp: 2026-12-15T15:05:05.897331+00:00
source: agentmemory
session_id: local-55e612faa1c5d77bb984dec9403ae4df998fc4ab58a227ce39269258d2c65b77
importance: 3
confidence: 1
---
# Summary

The user executed 'himalaya message --help' to understand the command-line interface for message management. This reveals the available operations for handling email-like messages and the supported backend protocols.

## Facts
- The 'himalaya' CLI manages messages using a shared API.
- Supported message subcommands: add, compose, copy, delete, forward, move, read, reply, send.
- Supports multiple backends: imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp.
- Configuration can be overridden via HIMALAYA_CONFIG or --config flag.
- Offers a --json flag for machine-readable output.

## Concepts
- CLI help
- email protocols
- himalaya cli
- RFC 5322

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
