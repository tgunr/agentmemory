---
type: CommandRun
title: Himalaya unread email search returned empty for both accounts
description: Ran himalaya envelope search for 'default' and 'gmail' accounts
resource: agentmemory://observation/obs_mxy7h70v_6c98fe2d1877
tags: ["himalaya email CLI", "unread mail search", "terminal command", "commandrun"]
timestamp: 2026-12-22T04:30:36.751202+00:00
source: agentmemory
session_id: local-4fce33aba846ce80634007dac78762b73f3dddf920eefd4b8ed06f463778ca14
importance: 2
confidence: 1
---
# Summary

A terminal command searched for unread emails across two himalaya accounts (default and gmail). Both queries completed successfully but returned no matching messages, indicating zero unread emails in either account.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -- 'flag unread' and same for --account gmail
- Both searches returned empty result tables (headers only, zero rows)
- Exit code: 0, no error, duration 1773ms, status ok

## Concepts
- himalaya email CLI
- unread mail search
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
