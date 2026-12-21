---
type: CommandRun
title: Inspect libredwg static/dynamic libs and DWG file content type
description: Checking DWG UTI plus libredwg.a/dylib dependencies and size on macOS
resource: agentmemory://observation/obs_mw9g9ykf_cb1f8380263e
tags: ["libredwg", "DWG file handling", "macOS UTI / kMDItemContentType", "static library symbol inspection (nm)", "otool dynamic library dependencies", "Homebrew library integration", "commandrun"]
timestamp: 2026-11-09T16:02:59.003844+00:00
source: agentmemory
session_id: local-1f28301d1d21594964207a1d5d9d73553a3bf4f15d6662387568057a6f54f82b
importance: 3
confidence: 1
---
# Summary

Investigated the macOS content type of a generated DWG at /tmp/dwgtest/out/in.dwg and the dependency profile of the Homebrew libredwg static and dynamic libraries. The DWG has no registered UTI, the static archive exposes no undefined zlib/iconv/pcre symbols in the filtered set, and the dylib depends only on libSystem (Homebrew libredwg 1.14.0), with the static archive being 33 MB.

## Facts
- mdls -name kMDItemContentType /tmp/dwgtest/out/in.dwg returned "dyn.ah62d4rv4ge80k75h" (dynamic, unregistered UTI — no DWG type association)
- nm -u /opt/homebrew/opt/libredwg/lib/libredwg.a filtered for _z*, _inflate, _deflate, _iconv, _pcre returned nothing (no matching undefined symbols)
- otool -L on /opt/homebrew/opt/libredwg/lib/libredwg.dylib lists only /opt/homebrew/opt/libredwg/lib/libredwg.0.dylib (compatibility version 1.0.0, current version 1.14.0) and /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 1359.0.0)
- libredwg.a size is 33M
- Command exit code 0

## Concepts
- libredwg
- DWG file handling
- macOS UTI / kMDItemContentType
- static library symbol inspection (nm)
- otool dynamic library dependencies
- Homebrew library integration

## Files
- `/tmp/dwgtest/out/in.dwg`
- `/opt/homebrew/opt/libredwg/lib/libredwg.a`
- `/opt/homebrew/opt/libredwg/lib/libredwg.dylib`

_Importance: 3 · Confidence: 1_
