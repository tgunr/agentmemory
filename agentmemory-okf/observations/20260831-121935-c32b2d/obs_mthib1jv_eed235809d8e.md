---
type: CommandRun
title: List contents of zip export archive
description: Inspecting /Users/davec/Downloads/0b23b38b-0db2-4f8b-b17d-2b9a640d6cc2.zip structure
resource: agentmemory://observation/obs_mthib1jv_eed235809d8e
tags: ["zip archive listing", "unzip -l", "export data", "asset server content", "commandrun"]
timestamp: 2026-08-31T17:22:51.161627+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 3
confidence: 1
---
# Summary

The terminal command listed the contents of a downloaded zip archive to inspect its structure. The archive contains a 30-day TTL export with small config JSONs plus a large number of binary asset-server content files, which is relevant for understanding export size and payload distribution.

## Facts
- Archive path: /Users/davec/Downloads/0b23b38b-0db2-4f8b-b17d-2b9a640d6cc2.zip
- Entries are nested under ttl/30d/export_data/aa359150-a257-48eb-b785-1abda508c826/
- prod-mc-auth-mgmt-api.json is 9195 bytes; prod-mc-billing.json is 99 bytes
- Many prod-mc-asset-server/<uuid>/content binary files range from about 99 KB to 2.44 MB, e.g. 0038ef4a-b91e-42f8-9591-f4aeb23ce637/content is 1456451 bytes and 2ef13e1a-c845-41b9-9dc8-e23b20802eb0/content is 2441611 bytes
- Output was truncated after the first ~25 entries and the total entry count from wc -l was not shown

## Concepts
- zip archive listing
- unzip -l
- export data
- asset server content

## Files
- `/Users/davec/Downloads/0b23b38b-0db2-4f8b-b17d-2b9a640d6cc2.zip`
- `ttl/30d/export_data/aa359150-a257-48eb-b785-1abda508c826/prod-mc-auth-mgmt-api.json`
- `ttl/30d/export_data/aa359150-a257-48eb-b785-1abda508c826/prod-mc-billing.json`

_Importance: 3 · Confidence: 1_
