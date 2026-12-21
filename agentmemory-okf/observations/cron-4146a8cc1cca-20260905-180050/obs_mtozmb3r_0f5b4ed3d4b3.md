---
type: CommandRun
title: himalaya message subcommand help output
description: Listed available message management subcommands and global options for the himalaya email CLI
resource: agentmemory://observation/obs_mtozmb3r_0f5b4ed3d4b3
tags: ["himalaya CLI", "email message management", "CLI subcommands", "configuration file override", "output format json/plain", "envelope id", "commandrun"]
timestamp: 2026-09-05T23:01:53.454055+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_180050
importance: 2
confidence: 1
---
# Summary

The agent ran `himalaya message --help` to discover the capabilities of the himalaya email CLI's message subcommand. The output enumerated all message operations (read, export, thread, write, reply, forward, edit, mailto, save, send, copy, move, delete) along with global config, output format, and logging options. This is exploratory/discovery information useful for constructing correct himalaya commands.

## Facts
- Usage: himalaya message [OPTIONS] <COMMAND>
- Subcommands: read, export, thread, write, reply, forward, edit, mailto, save, send, copy, move, delete, help
- A message consists of headers at the top and body at the bottom, separated by two new lines
- -c/--config <PATH> overrides the default config file path; paths are shell-expanded and canonicalized; other paths are merged with the first, allowing separation of public and private configs; env var HIMALAYA_CONFIG
- If the first config path does not exist, a wizard offers to assist in creating the configuration file
- -o/--output <FORMAT> accepts plain (default) or json; plain outputs plain text or table depending on the command
- --debug enables logs with spantrace, same as RUST_LOG=debug
- --trace enables verbose logs with backtrace, same as RUST_LOG=trace and RUST_BACKTRACE=1
- read/export/thread/reply/forward/edit/copy/move/delete operate on envelope ids; save and send take raw messages
- Exit code 0, no errors

## Concepts
- himalaya CLI
- email message management
- CLI subcommands
- configuration file override
- output format json/plain
- envelope id

_Importance: 2 · Confidence: 1_
