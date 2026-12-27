---
type: CommandRun
title: Scanned failed compression observations: 190 with content, 263 empty
description: Diagnostic scan of mem:obs files for failed compression entries
resource: agentmemory://observation/obs_mwurbuxb_0e4c4bb3744e
tags: ["memory compression failure", "observation reprocessing", "agentmemory state store", "commandrun"]
timestamp: 2026-11-24T13:55:33.071951+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

A Python script scanned all observation .bin files in the agentmemory state store, filtering for entries where compression status is "failed". It found 190 failures that still contain recoverable content and 263 that are empty. This indicates a significant portion of failed compressions are potentially re-processable.

## Facts
- 190 failed observations retain actual content (tool output, input, prompt, or response)
- 263 failed observations are truly empty (no content in any field)
- Failed-with-content samples span tool types: terminal, search_files, skill_manage, session_search
- Errors observed: "compression_failed" and "parse_failed", each with 1 attempt
- Tool output sizes range from 137 to 16539 chars among sampled failures

## Concepts
- memory compression failure
- observation reprocessing
- agentmemory state store

## Files
- `/Users/davec/data/agentmemory/data/state_store.db/mem%3Aobs%3A*.bin`

_Importance: 5 · Confidence: 1_
