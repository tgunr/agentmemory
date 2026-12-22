---
type: CommandRun
title: Turkish mojibake repaired via cp1254/cp857 encoding conversion
description: Python terminal command re-encoding garbled Turkish text
resource: agentmemory://observation/obs_mw8dzrj3_dd86a49e3f7b
tags: ["character encoding", "mojibake repair", "cp1254", "cp857", "Türkçe karakter kodlaması", "commandrun"]
timestamp: 2026-11-08T22:11:17.917001+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 4
confidence: 1
---
# Summary

A Python one-liner executed in the terminal repaired mojibake-affected Turkish text by individually encoding characters through cp1254 (with cp1250 fallback) and decoding the byte stream as cp857, successfully restoring proper Turkish characters such as ö, ş, ğ, and ı.

## Facts
- Input string '2000 Adet Seperat"r Arżivi Foto§raflŤ' contained misencoded Turkish characters
- Each character encoded to cp1254, falling back to cp1250 on UnicodeEncodeError
- Resulting byte stream decoded as cp857
- Recovered correct Turkish text: '2000 Adet Seperatör Arşivi Fotoğraflı'
- Hex output: 323030302041646574205365706572617494722041729f69766920466f746fa77261666c8d
- Command exited with code 0, no errors

## Concepts
- character encoding
- mojibake repair
- cp1254
- cp857
- Türkçe karakter kodlaması

_Importance: 4 · Confidence: 1_
