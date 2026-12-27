---
type: Error
title: Dry-run token-audit config patch failed: missing PyYAML
description: Attempted to run /tmp/add_token_audit_qc.py against copied config
resource: agentmemory://observation/obs_muqj5eta_39640a625edf
tags: ["PyYAML", "config patch", "token-audit QC", "error"]
timestamp: 2026-10-02T05:36:05.949078+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

The dry-run patch script could not execute because PyYAML is not installed in the Python environment. As a result, the token-audit QC change was not applied to the copied config, and the dry run produced no diff.

## Facts
- Command copied ~/.hermes/config.yaml to /tmp/cfg-dryrun.yaml, then ran python3 /tmp/add_token_audit_qc.py /tmp/cfg-dryrun.yaml
- Script failed with ModuleNotFoundError: No module named 'yaml'
- grep found 0 occurrences of "token-audit" in /tmp/cfg-dryrun.yaml
- Both ~/.hermes/config.yaml and /tmp/cfg-dryrun.yaml have 1191 lines, indicating no changes were applied

## Concepts
- PyYAML
- config patch
- token-audit QC

## Files
- `/tmp/add_token_audit_qc.py`
- `/tmp/cfg-dryrun.yaml`
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
