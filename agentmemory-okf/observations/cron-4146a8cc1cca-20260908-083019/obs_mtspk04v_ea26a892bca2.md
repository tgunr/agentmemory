---
type: CommandRun
title: himalaya envelope subcommand help
description: Discovered usage and options for listing/threading email envelopes
resource: agentmemory://observation/obs_mtspk04v_ea26a892bca2
tags: ["himalaya CLI", "email envelopes", "CLI help", "output format", "commandrun"]
timestamp: 2026-09-08T13:31:14.472425+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_083019
importance: 2
confidence: 1
---
# Summary

Help output was inspected for the `himalaya envelope` subcommand to learn how to list and thread email envelopes. It documents the config and output options plus debug/trace flags relevant for invocation and troubleshooting.

## Facts
- Usage: himalaya envelope [OPTIONS] <COMMAND>
- Subcommands: list (search and sort envelopes as a list), thread (search and sort envelopes as a thread), help
- An envelope is a small message representation containing a backend identifier, flags, and a few headers
- -c, --config <PATH> overrides the default config path; paths are shell-expanded/canonicalized; other paths merge with the first; env var HIMALAYA_CONFIG
- -o, --output <FORMAT> accepts plain (default) or json; json outputs a JSON-compatible object, plain outputs text or a table
- --debug enables spantrace logs (equiv RUST_LOG=debug)
- --trace enables verbose logs with backtrace (equiv RUST_LOG=trace and RUST_BACKTRACE=1)
- -h, --help prints help; -V, --version prints version

## Concepts
- himalaya CLI
- email envelopes
- CLI help
- output format

_Importance: 2 · Confidence: 1_
