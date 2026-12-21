---
type: CommandRun
title: Checked live v1.0.x git tags upstream and origin
description: Inspected remote tags for the hermes-agent repository in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxm0bunv_d4e885e282dc
tags: ["git ls-remote", "remote tags", "version tags", "upstream origin remotes", "commandrun"]
timestamp: 2026-12-13T15:37:16.027165+00:00
source: agentmemory
session_id: 20261213_093525_713bd6
importance: 2
confidence: 1
---
# Summary

The agent checked which v1.0.x release tags exist on the upstream and origin remotes. Upstream has v1.0.0 through v1.0.3 with known commit hashes, while origin showed no matching tags, which may affect version comparison or release synchronization.

## Facts
- Ran in ~/.hermes/hermes-agent and queried remote tags matching v1.0.x with git ls-remote --tags upstream and origin.
- Upstream live tags returned: v1.0.0 at c53eb4ed1981d8343aa7f64dbdf2444b3628a7a1, v1.0.1 at 64b4feacbb6c3f1ac31b9cd271cbb09d2ba46f48, v1.0.2 at 1b2bfa83bc7b66bfeafaacacaf711e560df19ee6, and v1.0.3 at be3ead9c1f29aa2236dfcc5f46f33122f15cb95a.
- Origin returned no v1.0.x tags in the filtered output.
- The query was filtered to refs/tags/v1.0.[0-9]+ and limited to the last 8 lines; each remote lookup used a 60-second timeout.
- Command exit code was 0 with no error; duration was 1304 ms.

## Concepts
- git ls-remote
- remote tags
- version tags
- upstream origin remotes

_Importance: 2 · Confidence: 1_
