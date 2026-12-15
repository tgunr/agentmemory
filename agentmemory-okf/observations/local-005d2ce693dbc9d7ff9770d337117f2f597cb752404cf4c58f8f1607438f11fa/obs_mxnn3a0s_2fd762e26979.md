---
type: CommandRun
title: Explore himalaya CLI help
description: Running help command for himalaya message read
resource: agentmemory://observation/obs_mxnn3a0s_2fd762e26979
tags: ["CLI help", "MIME parsing", "RFC 5322", "himalaya CLI", "commandrun"]
timestamp: 2026-12-14T19:02:13.372084+00:00
source: agentmemory
session_id: local-005d2ce693dbc9d7ff9770d337117f2f597cb752404cf4c58f8f1607438f11fa
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to inspect the help documentation for the 'himalaya message read' tool. This establishes the command syntax and available flags for reading email messages via the CLI.

## Facts
- himalaya message read displays a header block (Date, From, To, Cc, Subject)
- MIME parts are summarized with Content-* headers
- Part IDs in 'message read' match IDs used in 'attachments download'
- Supports --raw for RFC 5322 bytes and --json for parsed message output
- The --seen flag marks a message as read

## Concepts
- CLI help
- MIME parsing
- RFC 5322
- himalaya CLI

_Importance: 2 · Confidence: 1_
