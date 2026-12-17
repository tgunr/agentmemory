---
type: Error
title: Python execution failed due to missing dependency
description: Running remote audit script via SSH
resource: agentmemory://observation/obs_mx9jptrd_fe0b416e5c2f
tags: ["ModuleNotFoundError", "remote execution", "DXF flattening", "ezdxf", "error"]
timestamp: 2026-12-04T22:19:00.457315+00:00
source: agentmemory
session_id: 20261204_161559_3b4753
importance: 4
confidence: 1
---
# Summary

An attempt to run a remote diagnostic script to check spline flattening and floating point tolerances failed. The remote environment lacks the required 'ezdxf' Python library.

## Facts
- The script attempted to import 'ezdxf' on a remote host via SSH (pve.root).
- The execution resulted in a ModuleNotFoundError: No module named 'ezdxf'.
- The script was intended to audit DXF spline flattening tolerances using ezdxf and shapely.

## Concepts
- ModuleNotFoundError
- remote execution
- DXF flattening
- ezdxf

## Files
- `/tmp/hermes-verify-panel-audit-dxf-results.json`

_Importance: 4 · Confidence: 1_
