---
type: CommandRun
title: RSS feed availability check and CONFIG.md schema review
description: Terminal command tested six feed URLs and grepped docs/CONFIG.md for type/url fields
resource: agentmemory://observation/obs_mxw3m5bh_9cdb103824a9
tags: ["RSS/Atom feed validation", "Configuration schema (sources, type, url, subreddit, topics)", "HTTP status codes and content-type detection", "commandrun"]
timestamp: 2026-12-20T17:06:57.005218+00:00
source: agentmemory
session_id: local-f515907c2521c524b605dae0a877cb465d625d7815e2c29ca9b5a7a2a0376a0c
importance: 5
confidence: 1
---
# Summary

An automated terminal command probed six RSS/Atom feed endpoints to verify they are reachable and returning XML content, then inspected the project's CONFIG.md to confirm the source configuration schema (type, url, subreddit, topics). Most feeds responded successfully; thomasnet.com returned 403 and the sign shop vinyl query timed out. This matters for validating which feeds can be ingested and ensuring config field rules match the implementation.

## Facts
- Command ran in /tmp then /home/davec/.hermes/cache/scratch/js-verify, duration 33992 ms, exit code 0, no error
- woodworkingnetwork.com/rss.xml returned 200 application/rss+xml, 3156 bytes
- hnrss.org/newest?q=cabinet+CNC returned 200 application/xml, 512 bytes
- hnrss.org/newest?q=laser+cutter returned 200 application/xml, 14846 bytes
- lightburnsoftware.com/blogs/news.atom returned 200 application/atom+xml, 268369 bytes
- thomasnet.com/rss returned 403 text/html (blocked)
- hnrss.org/newest?q=sign+shop+vinyl returned 000 with 0 bytes (failed/timeout)
- CONFIG.md documents sources[].type as 'reddit' or 'web', sources[].url requiring http(s)://, subreddit optional for Reddit, and topics[] for skills
- CONFIG.md Python API shows source.type == "reddit" branching logic

## Concepts
- RSS/Atom feed validation
- Configuration schema (sources, type, url, subreddit, topics)
- HTTP status codes and content-type detection

## Files
- `/home/davec/.hermes/cache/scratch/js-verify/docs/CONFIG.md`

_Importance: 5 · Confidence: 1_
