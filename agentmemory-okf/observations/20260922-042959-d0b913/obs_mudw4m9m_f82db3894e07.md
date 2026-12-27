---
type: Search
title: Git grep for data_domain usages in lib.rs
description: Searched HEAD in openwarp repository for data_domain assignments
resource: agentmemory://observation/obs_mudw4m9m_f82db3894e07
tags: ["git grep", "code search", "data_domain", "ChannelState", "search"]
timestamp: 2026-09-23T09:18:23.671025+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

A git grep search was performed to find references to data_domain in app/src/lib.rs within the openwarp repository. A single match was found at line 1467 where data_domain is assigned from ChannelState::data_domain(), indicating the code retrieves the data domain from channel state.

## Facts
- Ran git grep -n "let data_domain\|data_domain =" HEAD -- app/src/lib.rs in /Users/davec/Work/openwarp
- Found match at app/src/lib.rs line 1467: let data_domain = ChannelState::data_domain();
- Command exited with code 0

## Concepts
- git grep
- code search
- data_domain
- ChannelState

## Files
- `app/src/lib.rs`

_Importance: 2 · Confidence: 1_
