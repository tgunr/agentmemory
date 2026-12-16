---
type: CommandRun
title: Run himalaya message --help
description: Discovering CLI usage for the himalaya mail client
resource: agentmemory://observation/obs_mxp0dtr1_4065a926f1dc
tags: ["CLI mail client", "RFC 5322", "IMAP/SMTP/JMAP", "MIME parts", "commandrun"]
timestamp: 2026-12-15T18:02:06.685387+00:00
source: agentmemory
session_id: local-2760f0cd5ddac39db74f8ad383f91712a20bb31b48276d915bb33e3495deb8fe
importance: 3
confidence: 1
---
# Summary

The user executed the help command for the 'himalaya message' subcommand to understand its capabilities. This reveals that the tool is a multi-protocol mail client capable of reading, composing, and sending messages across various backends.

## Facts
- The command used was /opt/homebrew/bin/himalaya message --help
- himalaya is a CLI tool for managing messages via shared APIs
- Supported subcommands include add, compose, copy, delete, forward, move, read, reply, and send
- Supports multiple backends: imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- Can output in JSON format using the --json flag
- Configuration can be overridden via HIMALAYA_CONFIG or --config

## Concepts
- CLI mail client
- RFC 5322
- IMAP/SMTP/JMAP
- MIME parts

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
