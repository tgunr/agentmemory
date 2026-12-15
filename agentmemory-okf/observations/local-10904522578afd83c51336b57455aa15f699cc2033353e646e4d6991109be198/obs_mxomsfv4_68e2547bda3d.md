---
type: CommandRun
title: Run Hermes cron job status check
description: Inspecting execution history for hermes-conversations-okf-mirror
resource: agentmemory://observation/obs_mxomsfv4_68e2547bda3d
tags: ["cron job", "RuntimeStoreError", "hermes", "commandrun"]
timestamp: 2026-12-15T11:41:33.904281+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 4
confidence: 1
---
# Summary

The user executed a terminal command to run the Hermes cron job and inspect its recent history. The output reveals a specific failure caused by an invalid_params error in the RuntimeStore, while recent runs appear successful.

## Facts
- Job ID: 4b310d35c4fd
- Job name: hermes-conversations-okf-mirror
- A recent execution (0ff06307...) failed with RuntimeStoreError: invalid_params
- Other recent runs succeeded

## Concepts
- cron job
- RuntimeStoreError
- hermes

_Importance: 4 · Confidence: 1_
