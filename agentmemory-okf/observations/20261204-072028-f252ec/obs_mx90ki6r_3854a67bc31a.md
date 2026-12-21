---
type: discovery
title: Inspect panel source perms, renderer env, timers, Samba xattrs on 10.1.2.1
description: Diagnostic SSH probe of panel rendering pipeline hosting and permissions
resource: agentmemory://observation/obs_mx90ki6r_3854a67bc31a
tags: ["SSH remote diagnostics", "POSIX directory permissions (namei)", "Python virtualenv discovery", "systemd timers", "Samba vfs objects streams_xattr", "Time Machine share configuration", "panel rendering pipeline", "discovery"]
timestamp: 2026-12-04T13:22:59.475527+00:00
source: agentmemory
session_id: 20261204_072028_f252ec
importance: 5
confidence: 1
---
# Summary

Probed the remote host 10.1.2.1 to determine how panel source files are exposed and rendered. Source directories under /beta/design/Laser/Panels are restricted to davec with 700 permissions, while the generated web cache (/beta/design/PanelWebcache/manifest.json) is root-owned and world-readable, and the renderer lives in /opt/panelrender with a dedicated venv. No panel/render systemd timer exists, and the beta Samba share uses streams_xattr with Time Machine enabled, which matters for how extended attributes / metadata behave on that share.

## Facts
- /beta/design/Laser/Panels/Categories path: / and beta owned root/davec, design, Laser owned davec:davec 755, but Panels and Categories are drwx------ davec:davec (mode 700)
- /beta/design/PanelWebcache is drwxr-xr-x root:root; its manifest.json is -rw-r--r-- root:root
- Renderer code found at /opt/panelrender/render_panels.py with virtualenv /opt/panelrender-venv (pyvenv.cfg present)
- No systemd timers matching "panel" or "render" (systemctl list-timers output empty for that grep)
- Samba global vfs objects = catia fruit streams_xattr; fruit:metadata = stream; fruit:model = MacSamba; fruit:aapl = yes
- [beta] share has fruit:time machine = yes and fruit:time machine max size = 3T
- Remote command executed as root@10.1.2.1 from local workdir /Volumes/www; exit code 0, 727ms

## Concepts
- SSH remote diagnostics
- POSIX directory permissions (namei)
- Python virtualenv discovery
- systemd timers
- Samba vfs objects streams_xattr
- Time Machine share configuration
- panel rendering pipeline

## Files
- `/beta/design/Laser/Panels/Categories`
- `/beta/design/PanelWebcache/manifest.json`
- `/opt/panelrender/render_panels.py`
- `/opt/panelrender-venv/pyvenv.cfg`

_Importance: 5 · Confidence: 1_
