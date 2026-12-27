---
type: CommandRun
title: Checked himalaya message read help output
description: Routine CLI help lookup for email reading command
resource: agentmemory://observation/obs_my0uuiv1_9a8774eb2ee6
tags: ["himalaya CLI", "email reading", "MIME parts", "commandrun"]
timestamp: 2026-12-24T01:00:22.141862+00:00
source: agentmemory
session_id: local-82fec1d5e4c0547378b7e52384175d7f38a3b9c2aea8382c4c461a716c4e6953
importance: 2
confidence: 1
---
# Summary

Looked up the help text for the himalaya message read subcommand to understand available options for reading emails. The command supports mailbox selection, raw RFC 5322 output, and JSON output, with MIME part IDs matching attachment download IDs.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --help | head -30
- Reads a message from the active account; renders minimal header block (Date, From, To, Cc, Subject) then walks MIME parts
- Each part summary prefixed with [ID] position, matching attachments list IDs for download
- Options: -m/--mailbox <NAME>, --raw (RFC 5322 bytes), --json (parsed message as JSON)
- HTML parts shown as summary only unless sole text part, then markup printed
- Exit code 0, no errors

## Concepts
- himalaya CLI
- email reading
- MIME parts

_Importance: 2 · Confidence: 1_
