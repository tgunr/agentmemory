---
type: CommandRun
title: Himalaya CLI Help Discovery
description: Checking help documentation for himalaya envelope search
resource: agentmemory://observation/obs_mxnp6z6v_4f562b08ebaa
tags: ["CLI help", "Query DSL", "Email backend", "himalaya", "commandrun"]
timestamp: 2026-12-14T20:01:05.191192+00:00
source: agentmemory
session_id: local-5bad0fe3fe6a19b4695e3f0865dff443a879fe502d5ca31b407c2053f505efe3
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the 'himalaya envelope search' tool to understand the query syntax and available flags. This reveals how to interact with mail envelopes using a unified interface across different backends.

## Facts
- Command used: himalaya envelope search --help
- Supports a shared query DSL for filtering envelopes (date, from, to, subject, body, flag)
- Supports sorting via 'order by' clause
- Options include --mailbox, --page, --page-size, --account, --backend, and --json
- Supported backends: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp

## Concepts
- CLI help
- Query DSL
- Email backend
- himalaya

_Importance: 2 · Confidence: 1_
