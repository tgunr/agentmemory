---
type: Search
title: Search for davec's home city/address in Hermes memory and profiles
description: grep for location-related phrases across memory and profile directories
resource: agentmemory://observation/obs_my0qneal_5c9c73c9f495
tags: ["memory search", "location query", "hermes profiles", "search"]
timestamp: 2026-12-23T23:02:51.165317+00:00
source: agentmemory
session_id: local-9992e7f36d2d56d37c8b4614cd9ab05ad6a4b1d16538918b6501cc6592746d9a
importance: 3
confidence: 1
---
# Summary

A grep search for location-related phrases across Hermes memory and profile directories returned matches only in the agentmemory_observer plugin source, not in actual stored memories. The home directory listing revealed numerous folders (Documents, Dropbox, basic-memory, agentmemory, diary, docs, etc.) that may contain additional personal information about davec's location.

## Facts
- grep -rilE "home city|home address|where davec lives|lives in" matched only /home/davec/.hermes/profiles/default/plugins/agentmemory_observer/__init__.py and its __pycache__ .pyc
- No direct memory entries containing those phrases were found in ~/.hermes/memories or ~/.hermes/profiles/default
- Home directory contains folders including Documents, Notes (not present at top level), Dropbox, basic-memory, agentmemory, data, diary, docs
- ~/Documents contains many subdirectories including 3DPrinting, All Notes, Arduino, Art, Articles, Astronomy, Audio, Auto, Aviation, Books, Business

## Concepts
- memory search
- location query
- hermes profiles

## Files
- `/home/davec/.hermes/profiles/default/plugins/agentmemory_observer/__init__.py`

_Importance: 3 · Confidence: 1_
