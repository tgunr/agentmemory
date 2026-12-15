---
type: file_write
title: Create App and OSS Evaluation Reference
description: Documentation for evaluating software ratings and open-source status
resource: agentmemory://observation/obs_muq3l47n_bfbef5f35905
tags: ["API-based software research", "Open-source vetting", "iTunes Search API", "GitHub repository analysis", "macOS compatibility detection", "file_write"]
timestamp: 2026-10-01T22:20:24.848033+00:00
source: agentmemory
session_id: 20261001_170117_bb89aa
importance: 5
confidence: 1
---
# Summary

The agent created a reference guide for evaluating commercial apps and open-source alternatives. This guide establishes a standardized methodology using official APIs and GitHub metadata to avoid stale or inaccurate third-party data.

## Facts
- Instructs to use iTunes Search API instead of scraping storefronts for accurate ratings and metadata.
- Provides curl commands for searching iOS (entity=software) and macOS (entity=macSoftware) apps.
- Emphasizes checking 'supportedDevices' to distinguish between native Mac apps and iPad/Catalyst apps.
- Defines criteria for vetting GitHub repositories: license presence, maintenance (pushed_at), and release frequency.
- Mandates reporting ratings alongside user counts to ensure statistical significance.

## Concepts
- API-based software research
- Open-source vetting
- iTunes Search API
- GitHub repository analysis
- macOS compatibility detection

## Files
- `references/app-and-oss-evaluation.md`

_Importance: 5 · Confidence: 1_
