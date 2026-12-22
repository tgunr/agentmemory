---
type: CommandRun
title: Python cp1254 to mac-turkish encoding conversion test
description: Tested Turkish strings with special characters for encoding compatibility
resource: agentmemory://observation/obs_mw8dut24_3c5984c426cc
tags: ["character encoding conversion", "cp1254", "mac-turkish", "Türkçe karakter kodlaması", "mojibake", "commandrun"]
timestamp: 2026-11-08T22:07:26.617188+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 5
confidence: 1
---
# Summary

A Python script tested encoding conversion from cp1254 to mac-turkish for several Turkish strings containing special characters. Successful conversions revealed character substitution patterns, while strings containing replacement characters or CJK ideographs failed because they cannot be encoded in cp1254. This investigation highlights data loss risks when converting between legacy Turkish encodings.

## Facts
- Command ran an inline python3 script converting strings from cp1254 to mac-turkish encoding
- 'Seperat”r' converted successfully to 'Seperatîr' with smart quote mapped to î
- '€er‡evelik' and '€er‡eve' converted to 'Äeráevelik' and 'Äeráeve' showing euro/dagger mojibake
- Strings containing U+FFFD replacement characters ('ask ata‡', 'Kap') failed during cp1254 encoding
- 'Duvar Wall Do吧' failed because Chinese character U+5427 is not representable in cp1254

## Concepts
- character encoding conversion
- cp1254
- mac-turkish
- Türkçe karakter kodlaması
- mojibake

_Importance: 5 · Confidence: 1_
