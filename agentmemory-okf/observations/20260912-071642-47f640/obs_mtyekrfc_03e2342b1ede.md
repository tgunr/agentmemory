---
type: Error
title: LevelDB .ldb footer parser crashes with IndexError
description: Parsing /tmp/hermes-ls-snapshot/*.ldb files
resource: agentmemory://observation/obs_mtyekrfc_03e2342b1ede
tags: ["LevelDB file format", "footer parsing", "block trailer", "error"]
timestamp: 2026-09-12T13:10:31.118618+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A Python script was run to inspect LevelDB .ldb files in /tmp/hermes-ls-snapshot/. The footer parsing produced bogus offsets (metaindex 0 0, index 0 1) because the footer slice was misaligned (56 bytes instead of the trailing 48 bytes). Consequently decode_block received a 1-byte slice and crashed with IndexError when reading the trailer's num_restarts field.

## Facts
- Script attempts to parse LevelDB .ldb footer and decode index blocks
- Footer varint decoding yielded metaindex offset=0 size=0, index offset=0 size=1 (clearly wrong)
- IndexError at decode_block line 15 when unpacking num_restarts from block trailer
- magic number search used rfind on bytes.fromhex('57fb808b247547db')
- Footer slice computed as data[magic_idx-48:magic_idx+8] (56 bytes, not correct 48-byte footer)

## Concepts
- LevelDB file format
- footer parsing
- block trailer

## Files
- `/tmp/hermes-ls-snapshot/*.ldb`

_Importance: 3 · Confidence: 1_
