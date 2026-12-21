---
type: CommandRun
title: Remote Unicode filename NFD-to-NFC comparison via SSH
description: Ran Python hash-comparison script on root@10.1.2.1 to check NFC-normalized counterparts of NFD filenames
resource: agentmemory://observation/obs_mw8dwzvy_279f58d01c6a
tags: ["Unicode normalization NFD/NFC", "Cyrillic filename normalization", "SHA256 file comparison", "Unicode нормализация имён файлов", "commandrun"]
timestamp: 2026-11-08T22:09:08.776109+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 5
confidence: 1
---
# Summary

A diagnostic SSH command ran a Python script on the remote host to detect and compare files whose names differ only by Unicode normalization (NFD vs NFC). The script found 33 identical file pairs and 24 cases where the NFD source file could not be accessed, indicating mostly successful normalization alignment with some missing source entries. This matters for identifying duplicate or inaccessible files caused by Unicode normalization inconsistencies in the design file store.

## Facts
- SSH command executed against root@10.1.2.1 with ConnectTimeout=8 and 240s timeout
- Python script read /tmp/design-nfd-list.txt, normalized basenames from NFD to NFC using unicodedata.normalize("NFC", ...)
- Compared SHA256 hashes of existing NFD source files and NFC target files; skipped pairs where NFC target did not exist
- Result Counter: {'same': 33, 'error': 24}
- 33 file pairs had identical content between NFD and NFC names; 24 errors were [Errno 2] No such file or directory for the NFD source path
- Affected files are under /beta/design/SEPERATORLER/Cnc-Deenler-ve-Modeller/ and contain Cyrillic text (Св. Благоверный Александр Невский)
- File extensions involved: .stl, .jpg, .rlf; directory variants include "...ростовой" and "...ростовой 2"

## Concepts
- Unicode normalization NFD/NFC
- Cyrillic filename normalization
- SHA256 file comparison
- Unicode нормализация имён файлов

## Files
- `/tmp/design-nfd-list.txt`
- `/beta/design/SEPERATORLER/Cnc-Deenler-ve-Modeller/`

_Importance: 5 · Confidence: 1_
