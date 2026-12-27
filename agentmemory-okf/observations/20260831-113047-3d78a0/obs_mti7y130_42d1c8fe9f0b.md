---
type: CommandRun
title: Inspected Claude.ai export manifest and 55MB ZIP archive contents
description: Terminal command read manifest JSON and listed zip entries
resource: agentmemory://observation/obs_mti7y130_42d1c8fe9f0b
tags: ["Claude.ai data export", "manifest JSON", "ZIP archive listing", "single-use export URL", "commandrun"]
timestamp: 2026-09-01T05:20:34.039898+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 4
confidence: 1
---
# Summary

A terminal command inspected a Claude.ai export manifest JSON and listed the contents of a 55MB ZIP archive. The manifest defines three batch export files (light_metadata, projects, conversations) each with a single-use download URL. The ZIP contains TTL export data including API management, billing, and asset server content under a tenant-specific directory.

## Facts
- Manifest file: /Users/davec/Downloads/manifest-abff1189-619a-44e1-85dc-40353df7068f-1788235400-452d0ff2-2026-09-01-04-03-43.json
- Manifest created_at: 2026-09-01T04:03:43.070685+00:00, version 1.0, total_files: 3
- Manifest lists three single-use export URLs for categories: light_metadata, projects, conversations
- ZIP file: /Users/davec/Downloads/0b23b38b-0db2-4f8b-b17d-2b9a640d6cc2.zip
- ZIP contains ttl/30d/export_data/aa359150-a257-48eb-b785-1abda508c826/ directory with prod-mc-auth-mgmt-api.json, prod-mc-billing.json, and multiple prod-mc-asset-server content files

## Concepts
- Claude.ai data export
- manifest JSON
- ZIP archive listing
- single-use export URL

## Files
- `/Users/davec/Downloads/manifest-abff1189-619a-44e1-85dc-40353df7068f-1788235400-452d0ff2-2026-09-01-04-03-43.json`
- `/Users/davec/Downloads/0b23b38b-0db2-4f8b-b17d-2b9a640d6cc2.zip`

_Importance: 4 · Confidence: 1_
