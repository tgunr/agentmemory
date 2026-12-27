---
type: CommandRun
title: Inspected agent.managed_worker and Java/Elasticsearch processes
description: Terminal diagnostic listing process counts, elapsed time, CPU, and RSS for managed workers and Java services
resource: agentmemory://observation/obs_mxudwq2h_916c525bca92
tags: ["process inspection", "ps aux / pgrep", "Elasticsearch JVM heap sizing", "FsCrawler", "agent.managed_worker", "commandrun"]
timestamp: 2026-12-19T12:19:34.265051+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal diagnostic to count and inspect agent.managed_worker processes and Java processes. The output showed six worker matches, a long-running Elasticsearch instance with a 16 GB heap, an FsCrawler instance, and multiple managed worker Python processes; because the output was truncated, details of the remaining processes were unavailable.

## Facts
- grep -c "agent.managed_worker" returned 6 matching lines from ps aux
- Elasticsearch JVM PID 8569: elapsed 5-13:11:10, 38.4% CPU, RSS 20490032 KB (~20.5 GB), heap -Xms16g -Xmx16g, G1GC, running from /opt/elasticsearch
- FsCrawler PID 8570: elapsed 5-13:11:10, 27.1% CPU, RSS 1306996 KB (~1.3 GB), -Xmx8g, config_dir /opt/fscrawler/config, index/collection alpha_content
- Four agent.managed_worker Python processes visible via pgrep: PIDs 3150614, 3384522, 3384681, 3384692 using /home/davec/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3 -m agent.managed_worker
- Command output was truncated after listing environment passthrough variable names; full details of remaining processes were not captured

## Concepts
- process inspection
- ps aux / pgrep
- Elasticsearch JVM heap sizing
- FsCrawler
- agent.managed_worker

_Importance: 3 · Confidence: 1_
