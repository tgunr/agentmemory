---
type: CommandRun
title: Search unread emails via himalaya
description: Checking default and gmail accounts for unread messages since 2026-12-13
resource: agentmemory://observation/obs_mxoni1yf_7e8f5f44db4b
tags: ["email search", "IMAP", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T12:01:28.935138+00:00
source: agentmemory
session_id: local-9e27fb11fdf2ef9d17433c21330bf45e8b8664d3c0a8ae378db6a44a3ff408a3
importance: 3
confidence: 1
---
# Summary

Executed terminal commands to search for unread emails in two configured accounts using himalaya. This was done to identify recent unprocessed communication and verify account configurations.

## Facts
- The 'default' account (davec@mac.com) has no unread envelopes.
- The 'gmail' account (davec@carltontc.com) has 2 unread envelopes: one from davec@mac.com and one from info@harveywoodworking.com.
- Himalaya config is located at ~/.config/himalaya/config.toml.

## Concepts
- email search
- IMAP
- himalaya CLI

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
