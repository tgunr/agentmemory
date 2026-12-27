---
type: WebFetch
title: Web extraction failed: Firecrawl plugin disabled
description: Attempt to extract https://pimalaya.org/himalaya/cli/configuration.html
resource: agentmemory://observation/obs_mtoj5vvt_7e94d2362b67
tags: ["web extraction", "Firecrawl plugin", "hermes plugin configuration", "webfetch"]
timestamp: 2026-09-05T15:21:13.377672+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 3
confidence: 1
---
# Summary

An attempt to fetch Himalaya CLI configuration documentation failed because the configured Firecrawl extraction backend is disabled. This blocks web-based content retrieval until the plugin is enabled or the backend configuration is changed.

## Facts
- The web_extract call targeted https://pimalaya.org/himalaya/cli/configuration.html with char_limit 8000.
- The request returned success false.
- The error states web.extract_backend is set to 'firecrawl', but the plugin 'web/firecrawl' is disabled in config.
- The suggested remediation is to enable the plugin with `hermes plugins enable web/firecrawl` or remove it from plugins.disabled.

## Concepts
- web extraction
- Firecrawl plugin
- hermes plugin configuration

_Importance: 3 · Confidence: 1_
