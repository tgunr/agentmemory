---
type: CommandRun
title: Encoding detection test for Turkish byte sequence
description: Python decoded bytes [0x80,0x87,0x94,0x97,0x9f,0xff] across 10 encodings
resource: agentmemory://observation/obs_mw8dv8xf_e7e071a0e850
tags: ["character encoding detection", "code pages", "Turkish encoding", "Türkçe kodlama", "cp857", "cp1254", "commandrun"]
timestamp: 2026-11-08T22:07:47.184491+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 5
confidence: 1
---
# Summary

A Python script tested how ten different character encodings interpret the same six-byte sequence, likely to identify the source encoding of Turkish text. The results show cp857 yields proper Turkish characters (Ççöùş), while cp1254/cp1252 map the bytes to Western European symbols, and iso8859_9 cannot decode most of them. This matters for correctly interpreting legacy byte data where the encoding is unknown.

## Facts
- Encodings tested: cp857, cp1254, cp1252, mac_turkish, mac_roman, cp850, cp437, iso8859_9, cp1250, cp1251
- cp857 decoded bytes to 'Ççöùş\xa0' (Turkish code page)
- cp1254 and cp1252 both decoded to '€‡"—Ÿÿ'
- cp1251 decoded to 'Ђ‡"—џя' (Cyrillic Windows)
- iso8859_9 failed to decode most bytes (0x80,0x87,0x94,0x97,0x9f unmapped)
- mac_turkish and mac_roman both produced 'Äáîóüˇ'
- cp850 and cp437 both produced 'Ççöùƒ\xa0'

## Concepts
- character encoding detection
- code pages
- Turkish encoding
- Türkçe kodlama
- cp857
- cp1254

## Files
- `<inline python script>`

_Importance: 5 · Confidence: 1_
