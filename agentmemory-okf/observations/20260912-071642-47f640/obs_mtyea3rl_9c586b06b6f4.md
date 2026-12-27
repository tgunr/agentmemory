---
type: CommandRun
title: Scan Hermes snapshot files for lastSessionId occurrences
description: Python byte-pattern search across /tmp/hermes-ls-snapshot/*
resource: agentmemory://observation/obs_mtyea3rl_9c586b06b6f4
tags: ["binary key-value store", "session storage", "Hermes desktop", "byte pattern scanning", "commandrun"]
timestamp: 2026-09-12T13:02:13.900710+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A Python script scanned Hermes desktop snapshot files for all occurrences of lastSessionId. Five matches were found in MANIFEST-000001, showing the key stored under profile.default alongside other Hermes desktop state keys. This reveals the binary serialization layout used for session persistence in Hermes storage.

## Facts
- Searched all files in /tmp/hermes-ls-snapshot/* for byte pattern b'lastSessionId'
- Found 5 occurrences in MANIFEST-000001 at byte offsets 119183, 329129, 329522, 427175, 427285
- Keys appear as hermes.desktop.lastSessionId.profile.default with binary length-prefixed values
- Nearby keys include hermes:composer-drafts:v3, hermes.desktop.inflightTurnJournal.v1, hermes:desktop:zoomLevel
- Storage format is a binary key-value store with META file references

## Concepts
- binary key-value store
- session storage
- Hermes desktop
- byte pattern scanning

## Files
- `/tmp/hermes-ls-snapshot/MANIFEST-000001`

_Importance: 5 · Confidence: 1_
