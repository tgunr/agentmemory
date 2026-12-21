---
type: FileRead
title: Read Amazon access design document
description: post_tool_call hook for read_file on kanban attachment
resource: agentmemory://observation/obs_mxuef8gz_7a5255f75cc6
tags: ["security design document", "threat model", "Keychain secret storage", "browser automation", "kanban task card", "fileread"]
timestamp: 2026-12-19T12:33:57.923842+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 5
confidence: 1
---
# Summary

A post_tool_call hook recorded a successful read_file operation on the DESIGN.md kanban attachment for Amazon access task t_9f86a4a2. The document establishes the security contract for browser-based Amazon automation, defining hard rules around credential handling, a 10-item threat model, and secret storage in the OS Keychain. This matters because it captures architectural decisions that implementation cards must follow.

## Facts
- Tool read /home/davec/.hermes/kanban/attachments/t_9f86a4a2/DESIGN.md
- Task ID c4e37d0a-851b-49ec-afc9-c31973de716a, tool call ID call_bfe5b0e4fe7b5fc14a823e99
- Document covers Amazon access credentials, session, and safety design for task t_9f86a4a2
- Implementation uses browser automation against amazon.com with user-established session
- Keychain service name is hermes-amazon; SecretName enum in src/amazon_access/secrets.py is single source of truth
- Hard rules: agent never sees/stores Amazon password, OTP, cookies, or secrets in files/env/logs/git
- Threat model lists T1-T10 with mitigations including idempotency ledger, HMAC audit chain, single-flight lock

## Concepts
- security design document
- threat model
- Keychain secret storage
- browser automation
- kanban task card

## Files
- `/home/davec/.hermes/kanban/attachments/t_9f86a4a2/DESIGN.md`

_Importance: 5 · Confidence: 1_
