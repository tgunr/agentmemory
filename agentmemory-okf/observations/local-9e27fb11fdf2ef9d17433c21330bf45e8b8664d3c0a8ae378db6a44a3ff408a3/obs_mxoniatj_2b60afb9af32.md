---
type: discovery
title: Himalaya CLI Help Discovery
description: Inspecting 'himalaya message read' command options
resource: agentmemory://observation/obs_mxoniatj_2b60afb9af32
tags: ["CLI help", "email client", "RFC 5322", "himalaya", "discovery"]
timestamp: 2026-12-15T12:01:40.423917+00:00
source: agentmemory
session_id: local-9e27fb11fdf2ef9d17433c21330bf45e8b8664d3c0a8ae378db6a44a3ff408a3
importance: 2
confidence: 1
---
# Summary

The user executed 'himalaya message read --help' to understand how to read email messages via the Himalaya CLI. The output provides detailed information on arguments, mailbox selection, account overriding, and output formats like raw RFC 5322 or JSON.

## Facts
- Command: 'himalaya message read [OPTIONS] <ID>'
- Supports '--raw' for RFC 5322 bytes and '--json' for parsed JSON output
- Can specify mailbox with '-m/--mailbox' and account with '-a/--account'
- The '--seen' flag marks a message as seen upon reading
- Supports multiple config files via '-c/--config' using colon-delimited paths

## Concepts
- CLI help
- email client
- RFC 5322
- himalaya

## Files
- `none`

_Importance: 2 · Confidence: 1_
