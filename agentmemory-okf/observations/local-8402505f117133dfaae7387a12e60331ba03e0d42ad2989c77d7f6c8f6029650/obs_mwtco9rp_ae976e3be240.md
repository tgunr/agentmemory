---
type: CommandRun
title: Analyze memory compression performance
description: Querying agent memory health metrics via local API
resource: agentmemory://observation/obs_mwtco9rp_ae976e3be240
tags: ["system performance monitoring", "error rate analysis", "latency optimization", "commandrun"]
timestamp: 2026-11-23T14:17:31.752106+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 8
confidence: 1
---
# Summary

The user executed a curl command to inspect the health metrics of the memory compression component. The results indicate critical performance issues, characterized by extremely high latency and a failure rate exceeding 50%.

## Facts
- Compression function (mem::compress) has a failure rate of 52.9%
- Average latency for compression is 29,713.4 ms
- Total calls: 55,898; Successes: 26,337; Failures: 29,561

## Concepts
- system performance monitoring
- error rate analysis
- latency optimization

_Importance: 8 · Confidence: 1_
