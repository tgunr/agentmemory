---
type: CommandRun
title: Explored himalaya envelope list options and folders subcommand
description: Checked available mailbox commands in himalaya CLI
resource: agentmemory://observation/obs_my0phsoy_cea8c433645c
tags: ["himalaya CLI", "email envelope listing", "mailbox management", "commandrun"]
timestamp: 2026-12-23T22:30:30.274272+00:00
source: agentmemory
session_id: local-257a75407ec8f099e887527e3b269f4f13ac029da6cd8e269373313d4158afcd
importance: 3
confidence: 1
---
# Summary

Investigated himalaya CLI capabilities for reading email. The envelope list command exists with pagination and mailbox filtering options, but there is no 'folders' subcommand — folder/mailbox listing must use a different command path.

## Facts
- himalaya envelope list lists envelopes for the active account, ordered by date descending
- Supported options include --mailbox (-m), --page (-p), --page-size (-s), --max-width (-w), --recipient (-r)
- himalaya folders list subcommand does not exist (unrecognized subcommand)
- Mailbox name is looked up case-insensitively against [mailbox.alias]; raw backend-native ids accepted

## Concepts
- himalaya CLI
- email envelope listing
- mailbox management

_Importance: 3 · Confidence: 1_
