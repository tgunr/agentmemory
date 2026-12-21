---
type: CommandRun
title: DXF audit on remote host for Art_Nouveau 1149.dxf
description: SSH to 10.1.2.1 and run ezdxf audit using panelrender venv
resource: agentmemory://observation/obs_mx9iwnwj_bfca3ae82ca8
tags: ["ezdxf DXF audit", "ACAD_PROXY_OBJECT", "ACAD_VISUALSTYLE dictionary", "SSH remote execution", "Python virtualenv", "commandrun"]
timestamp: 2026-12-04T21:56:19.843103+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 4
confidence: 1
---
# Summary

An ezdxf audit of 1149.dxf was run on remote host 10.1.2.1 via SSH. The audit found three invalid ACAD_PROXY_OBJECT entries in the ACAD_VISUALSTYLE dictionary and removed them. The command completed successfully with exit code 0.

## Facts
- Command executed over SSH as root to 10.1.2.1 with a 30s timeout.
- Python interpreter was /opt/panelrender-venv/bin/python with PYTHONPATH=/tmp/hermes-verify-panel-audit-deps.
- Ran ezdxf.readfile("/beta/design/Laser/Panels/Categories/Art_Nouveau/1149.dxf").audit() and printed the first three fixes.
- Output reported three AuditError.REMOVED_INVALID_DXF_OBJECT entries (code 12) removing ACAD_PROXY_OBJECT(#2F), (#31), and (#30) from DICTIONARY<ACAD_VISUALSTYLE>, which expected VISUALSTYLE.
- Exit code was 0 with no error; duration was 1039 ms.

## Concepts
- ezdxf DXF audit
- ACAD_PROXY_OBJECT
- ACAD_VISUALSTYLE dictionary
- SSH remote execution
- Python virtualenv

## Files
- `/beta/design/Laser/Panels/Categories/Art_Nouveau/1149.dxf`

_Importance: 4 · Confidence: 1_
