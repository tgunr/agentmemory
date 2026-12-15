---
type: CommandRun
title: Check himalaya message read help
description: Exploring command-line interface for email message reading
resource: agentmemory://observation/obs_mxnp7nvv_3cf47397b9ea
tags: ["CLI help", "MIME parsing", "RFC 5322", "himalaya", "email client", "commandrun"]
timestamp: 2026-12-14T20:01:37.195090+00:00
source: agentmemory
session_id: local-5bad0fe3fe6a19b4695e3f0865dff443a879fe502d5ca31b407c2053f505efe3
importance: 2
confidence: 1
---
# Summary

The user ran the help command for 'himalaya message read' to understand how to retrieve and parse email messages. The output details how to handle MIME parts, attachments, and different output formats like raw bytes or JSON.

## Facts
- Command: himalaya message read --help
- Usage: himalaya message read [OPTIONS] <ID>
- Supports --raw for RFC 5322 bytes and --json for parsed JSON output
- Can mark message as seen with --seen flag
- Allows specifying mailbox with -m/--mailbox and account with -a/--account
- Supports multiple config files via -c/--config delimited by colon

## Concepts
- CLI help
- MIME parsing
- RFC 5322
- himalaya
- email client

_Importance: 2 · Confidence: 1_
