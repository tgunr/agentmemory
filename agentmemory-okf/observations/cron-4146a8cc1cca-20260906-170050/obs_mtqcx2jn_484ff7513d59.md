---
type: CommandRun
title: himalaya message CLI help output
description: Inspected the himalaya message subcommand usage and options
resource: agentmemory://observation/obs_mtqcx2jn_484ff7513d59
tags: ["himalaya CLI", "email message management", "CLI output formats", "envelope id", "commandrun"]
timestamp: 2026-09-06T22:01:56.765743+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_170050
importance: 2
confidence: 1
---
# Summary

The agent ran himalaya message --help to discover available message management subcommands and global CLI options. The output confirms himalaya supports reading, composing, sending, copying, moving, deleting, and editing email messages through envelope ids.

## Facts
- himalaya message manages email message content via subcommands: read, export, thread, write, reply, forward, edit, mailto, save, send, copy, move, delete, and help.
- Messages consist of headers and a body separated by two new lines; most operations target messages by envelope id(s).
- Global options include -c/--config PATH to override the config path (env HIMALAYA_CONFIG), -o/--output FORMAT with plain or json and default plain, --debug, --trace, -h/--help, and -V/--version.
- The command exited with code 0 and no error output.

## Concepts
- himalaya CLI
- email message management
- CLI output formats
- envelope id

_Importance: 2 · Confidence: 1_
