---
type: CommandRun
title: Explore himalaya message CLI
description: Investigating message management capabilities via terminal
resource: agentmemory://observation/obs_mxno50kw_a15e5b1246bf
tags: ["CLI message management", "MIME parts", "RFC 5322", "himalaya CLI", "commandrun"]
timestamp: 2026-12-14T19:31:34.064654+00:00
source: agentmemory
session_id: local-9817207d7e45ebdf8881aa7074c6119aa3f98c96af887c506c3363798048a5aa
importance: 3
confidence: 1
---
# Summary

The user executed help commands for the 'himalaya message' utility to understand its syntax and available subcommands. This discovery phase establishes how to interact with email/messages via the CLI.

## Facts
- himalaya is a CLI tool for managing messages using a shared API.
- Supports subcommands: add, compose, copy, delete, forward, move, read, reply, send.
- Allows overriding config path via -c or --config and account via -a or --account.
- Supports multiple backends including imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, and smtp.
- Can output data in JSON format using the --json flag.

## Concepts
- CLI message management
- MIME parts
- RFC 5322
- himalaya CLI

## Files
- `himalaya`

_Importance: 3 · Confidence: 1_
