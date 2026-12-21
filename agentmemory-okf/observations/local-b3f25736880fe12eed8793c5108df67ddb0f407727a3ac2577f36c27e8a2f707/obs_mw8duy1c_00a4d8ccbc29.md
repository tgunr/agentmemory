---
type: CommandRun
title: Comparison of mac-turkish and cp1254 encoding for Turkish characters
description: Python script comparing hex byte representations between Mac Turkish and Windows cp1254
resource: agentmemory://observation/obs_mw8duy1c_00a4d8ccbc29
tags: ["character encoding", "code page comparison", "mac-turkish", "cp1254", "Turkish character encoding", "legacy encoding", "commandrun"]
timestamp: 2026-11-08T22:07:33.068662+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 4
confidence: 1
---
# Summary

A Python script compared byte-level encoding of Turkish characters and symbols under mac-turkish versus cp1254 code pages. The results show mac-turkish lacks the Euro sign (replaced by ?) and uses different code points than Windows cp1254 for most Turkish letters. This is relevant for legacy data interchange between Mac and Windows Turkish systems.

## Facts
- mac-turkish encodes 'Ç' as byte 82 while cp1254 encodes it as c7
- mac-turkish cannot represent '€' and replaces it with 3f (?), while cp1254 encodes it as 80
- mac-turkish maps 'ı' to dd and 'İ' to dc, whereas cp1254 maps 'ı' to fd and 'İ' to dd
- mac-turkish maps '‡' to e0 and '”' to d3, while cp1254 maps '‡' to 87 and '”' to 94
- '€er‡evelik' produces mac-turkish hex 3f6572e06576656c696b versus cp1254 hex 806572876576656c696b
- 'Seperat”r' produces mac-turkish hex 53657065726174d372 versus cp1254 hex 536570657261749472

## Concepts
- character encoding
- code page comparison
- mac-turkish
- cp1254
- Turkish character encoding
- legacy encoding

_Importance: 4 · Confidence: 1_
