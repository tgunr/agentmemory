---
type: CommandRun
title: Checked upstream v1.0.3 tags and main divergence
description: Git tag/version audit in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxm0c2m9_9bfb2038fd3d
tags: ["git annotated tags", "tag dereferencing", "upstream synchronization", "commit range", "release versioning", "commandrun"]
timestamp: 2026-12-13T15:37:26.337553+00:00
source: agentmemory
session_id: 20261213_093525_713bd6
importance: 4
confidence: 1
---
# Summary

The command mapped multiple upstream tags for v1.0.3 and compared them with the local annotated tag, revealing different tag targets and peeled commits. It also showed upstream/main is 198 commits beyond v1.0.3, which matters for release synchronization and version-tag consistency.

## Facts
- Command exited 0 in /Users/davec/.hermes/hermes-agent; local tag v1.0.3 is annotated and peels to commit 0d1146454c1f98757ec420f14ab480c29dc8367e.
- Upstream tag canary.20261212T203744Z-v1.0.3 points to c867fba03881cf3406f6bfa30d723732337c95c8 and peels to 0d1146454c1f98757ec420f14ab480c29dc8367e.
- Upstream tag canary.20261213T065224Z-v1.0.3 points to c9e2a60960be5d5536245e871ad64152cbe1ab1a and peels to df4f9c5101ab6a7368e185cbc84e8112023cc1e0.
- Upstream tag rc.1-v1.0.3 points to 00c5ec41e9408ea36cf5888f5865cc01382dedb2 and peels to 0d1146454c1f98757ec420f14ab480c29dc8367e.
- Upstream tag v1.0.3 points to be3ead9c1f29aa2236dfcc5f46f33122f15cb95a and peels to 0d1146454c1f98757ec420f14ab480c29dc8367e.
- upstream/main HEAD is fc72336501d5b7db330bf984ef57c306ae43b944, 198 commits ahead of v1.0.3; HEAD commit date is 2026-12-13 07:17:56 -0800 with subject "ci: launch installed MSIX apps on GitHub-hosted Windows runners".

## Concepts
- git annotated tags
- tag dereferencing
- upstream synchronization
- commit range
- release versioning

_Importance: 4 · Confidence: 1_
