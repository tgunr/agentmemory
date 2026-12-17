---
type: CommandRun
title: Discover himalaya CLI usage
description: Checking help menus for email management tool
resource: agentmemory://observation/obs_mxr8u48k_3b29a7168aaf
tags: ["CLI email management", "IMAP", "JMAP", "Gmail API", "Microsoft Graph", "commandrun"]
timestamp: 2026-12-17T07:34:16.052283+00:00
source: agentmemory
session_id: local-1a0a3005eb298fa79d35ced8f436ffd9d0b41106bbc42511913aae494948babc
importance: 3
confidence: 1
---
# Summary

The user executed help commands for the 'himalaya' CLI to understand its capabilities and command structure. This discovery step identifies how to interact with mailboxes, envelopes, and accounts through the tool.

## Facts
- himalaya is a CLI tool to manage emails via various protocols (IMAP, JMAP, Gmail, MS Graph, etc.).
- The `envelope` command manages email envelopes and supports a shared search query DSL.
- Command `himalaya envelope list` allows paging, mailbox filtering, and recipient rendering.
- Configuration can be overridden via the `-c` flag or `HIMALAYA_CONFIG` environment variable.

## Concepts
- CLI email management
- IMAP
- JMAP
- Gmail API
- Microsoft Graph

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
