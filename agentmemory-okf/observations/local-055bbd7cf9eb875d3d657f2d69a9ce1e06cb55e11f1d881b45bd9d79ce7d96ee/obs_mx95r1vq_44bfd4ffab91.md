---
type: CommandRun
title: Panelrender gray-tag filter patch and service verification
description: Remote SSH patch to render_panels.py followed by compile, service start, and manifest check
resource: agentmemory://observation/obs_mx95r1vq_44bfd4ffab91
tags: ["panelrender", "tag filtering", "gray tag exclusion", "systemd service start", "Python string replacement", "manifest validation", "SSH remote execution", "commandrun"]
timestamp: 2026-12-04T15:48:03.014708+00:00
source: agentmemory
session_id: local-055bbd7cf9eb875d3d657f2d69a9ce1e06cb55e11f1d881b45bd9d79ce7d96ee
importance: 6
confidence: 1
---
# Summary

An SSH remote edit added gray as an exclusion tag alongside exclude in the panelrender filter, then the service was started and verified through logs and the generated manifest. The render run completed with zero failures and the listed Flow outputs.

## Facts
- SSH command to root@10.1.2.1 completed successfully after 49053 ms with exit_code 0 and no error.
- Backed up /opt/panelrender/render_panels.py to /opt/panelrender/render_panels.py.before-gray-tag before editing.
- Patched a Python condition so tag exclusion matches the first line of a tag casefolded as either exclude or gray, after asserting the old string occurred exactly once.
- Compiled /opt/panelrender/render_panels.py with /opt/panelrender-venv/bin/python -m py_compile, started panelrender.service, and checked Result=success and ExecMainStatus=0.
- Journal check reported items=178 rendered=7 reused=171 failures=0 categories=13.
- Manifest /beta/design/PanelWebcache/manifest.json was generated at 2026-12-04T15:48:02+00:00 with failures 0.
- Flow category designs after the change were Flow Aspire.bmp, Flow.png, and Flow1.svg.

## Concepts
- panelrender
- tag filtering
- gray tag exclusion
- systemd service start
- Python string replacement
- manifest validation
- SSH remote execution

## Files
- `/opt/panelrender/render_panels.py`
- `/opt/panelrender/render_panels.py.before-gray-tag`
- `/beta/design/PanelWebcache/manifest.json`

_Importance: 6 · Confidence: 1_
