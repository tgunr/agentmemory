---
type: CommandRun
title: Explored himalaya CLI mailbox listing and filter options
description: Ran himalaya envelope list --help and himalaya mailbox list --account default
resource: agentmemory://observation/obs_mxvoefny_ff4263bf1ebb
tags: ["himalaya email CLI", "mailbox management", "IMAP folders", "correo electrónico", "commandrun"]
timestamp: 2026-12-20T10:01:02.924878+00:00
source: agentmemory
session_id: local-122d39125814ea73d7852678eafd6a1fc9053034919f2f3febf56106536660b2
importance: 4
confidence: 1
---
# Summary

The user inspected the himalaya email CLI's help output for mailbox/folder filtering options and then listed all mailboxes under the default account. This reveals the configured folder structure and how the --mailbox parameter resolves aliases, which is relevant for building email retrieval or automation workflows against specific folders.

## Facts
- himalaya binary located at /opt/homebrew/bin/himalaya
- --mailbox flag looks up names against [mailbox.alias] case-insensitively; raw backend-native ids accepted and returned verbatim when no alias matches
- Omitting --mailbox falls back to the id mapped to the inbox alias
- --has-attachment populates the ATT column and may cost an extra lookup per envelope depending on backend
- Default account "default" has 16 mailboxes: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages
- Command exit code was 0 with no errors

## Concepts
- himalaya email CLI
- mailbox management
- IMAP folders
- correo electrónico

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
