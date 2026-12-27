---
type: CommandRun
title: Decode DOSATTRIB extended attribute from base64
description: Parse Samba DOSATTRIB xattr structure (version, attr, timestamps)
resource: agentmemory://observation/obs_mw6yjq96_daf3787425dd
tags: ["DOSATTRIB xattr", "Samba file attributes", "extended attributes", "struct unpack", "commandrun"]
timestamp: 2026-11-07T22:11:09.351383+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 4
confidence: 1
---
# Summary

Decoded a 24-byte DOSATTRIB extended attribute blob using Python struct. The header indicates version 0x00050000 with DOS attribute flags 0x5 (hidden+system). Four trailing 32-bit fields represent create/access/write/change timestamps. This appears to be inspecting Samba/Windows file attribute metadata stored as an xattr.

## Facts
- Base64 'AAAFAAUAAAARAAAAEAAAAIC0qGIFbNkB' decodes to 24 bytes (hex: 0000050005000000110000001000000080b4a862056cd901)
- version = 327680 (0x00050000), attr = 0x5 (hidden + system)
- create = 17, access = 16 (likely 100ns/epoch units or small counters)
- write = 1655223424, change = 31026181 (likely Unix epoch seconds / nanoseconds)
- Structure: two uint32 header (version, attr) followed by four uint32 timestamp fields at offsets 8,12,16,20

## Concepts
- DOSATTRIB xattr
- Samba file attributes
- extended attributes
- struct unpack

_Importance: 4 · Confidence: 1_
