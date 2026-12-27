---
type: CommandRun
title: Check installed Python packages on remote panelrender venv
description: SSH probe for scipy, cv2, skimage, shapely availability
resource: agentmemory://observation/obs_mx99pktr_439fbb597ec4
tags: ["remote environment inspection", "Python dependency availability", "panelrender venv", "commandrun"]
timestamp: 2026-12-04T17:38:52.719308+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 3
confidence: 1
---
# Summary

An SSH probe queried the remote panelrender venv to verify availability of four image/geometry libraries. All four (scipy, cv2, skimage, shapely) are absent, indicating they must be installed before any code relying on them can run on that host.

## Facts
- Remote host: root@10.1.2.1
- Python venv: /opt/panelrender-venv/bin/python
- scipy: not installed (False)
- cv2 (OpenCV): not installed (False)
- skimage (scikit-image): not installed (False)
- shapely: not installed (False)
- Command exited with code 0, no error

## Concepts
- remote environment inspection
- Python dependency availability
- panelrender venv

_Importance: 3 · Confidence: 1_
