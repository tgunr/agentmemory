---
type: CommandRun
title: Failed attempt to read session binary data
description: Parsing session memory from state_store.db
resource: agentmemory://observation/obs_mrxfbsu6_8bb60e729c63
tags: ["binary data parsing", "UnicodeDecodeError", "state management", "state_store.db", "commandrun"]
timestamp: 2026-07-23T11:24:21.819872+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 3
confidence: 1
---
# Summary

The agent attempted to inspect session data by reading a binary file and parsing the leading JSON object. The attempt failed because the binary data contains non-UTF-8 sequences that the Python script could not decode during the read process.

## Facts
- Command attempted to read /Users/davec/data/agentmemory/data/state_store.db/mem%3Asessions.bin
- The python script failed with a UnicodeDecodeError: 'utf-8' codec can't decode byte 0xba
- The error occurred at position 45884 in the data stream

## Concepts
- binary data parsing
- UnicodeDecodeError
- state management
- state_store.db

## Files
- `/Users/davec/data/agentmemory/data/state_store.db/mem%3Asessions.bin`

_Importance: 3 · Confidence: 1_
