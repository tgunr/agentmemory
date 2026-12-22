---
type: CommandRun
title: Python script compared cp1254/cp1250/cp857 byte and character mappings
description: Terminal executed an inline Python snippet testing Windows and DOS code page encodings
resource: agentmemory://observation/obs_mw8dzdph_4d4b27d27087
tags: ["character encoding", "code pages", "cp1254", "cp1250", "cp857", "mojibake", "kod sayfası", "karakter kodlaması", "commandrun"]
timestamp: 2026-11-08T22:11:00.003351+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 5
confidence: 1
---
# Summary

An inline Python script was run to compare how specific byte values decode and how specific characters encode across cp1254 (Turkish Windows), cp1250 (Central European Windows), and cp857 (DOS Turkish). The results show divergent mappings, especially for 0x8d/0x9f which map to Ť/ź only in cp1250, and confirm § and ” share encodings across cp1254/cp1250. This is relevant for diagnosing or fixing text encoding mismatches and mojibake involving Central European and Turkish code pages.

## Facts
- Command tested bytes 0x81,0x87,0x8d,0x8f,0x90,0x94,0x97,0x98,0x9a,0x9f,0xa7,0x8c decoded under cp1254, cp1250, cp857
- Byte 0x8d decodes to Ť in cp1250 and ı in cp857, but is replacement/undefined in cp1254
- Byte 0x9f decodes to ź in cp1250 and ş in cp857, but is replacement/undefined in cp1254
- Character § encodes to a7 in both cp1254 and cp1250
- Character ” encodes to 94 in both cp1254 and cp1250
- Ť encodes only under cp1250 (8d); ź encodes only under cp1250 (9f); cp1254 cannot encode either
- Exit code 0, no error output

## Concepts
- character encoding
- code pages
- cp1254
- cp1250
- cp857
- mojibake
- kod sayfası
- karakter kodlaması

## Files
- `terminal`

_Importance: 5 · Confidence: 1_
