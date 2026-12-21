---
type: CommandRun
title: Inspect panelrender.service definition and related paths on pve host
description: SSH command read systemd unit and listed /opt and PanelWebcache contents
resource: agentmemory://observation/obs_mx9jrz22_dbc0e3bb6b16
tags: ["systemd oneshot service", "ZFS mount dependency", "RequiresMountsFor", "Python virtualenv", "panel gallery preview rendering", "commandrun"]
timestamp: 2026-12-04T22:20:40.634079+00:00
source: agentmemory
session_id: 20261204_161559_3b4753
importance: 4
confidence: 1
---
# Summary

Inspected the panelrender systemd service on the remote Proxmox host to understand how panel previews are rendered. The service is a oneshot unit running /opt/panelrender/render_panels.py with the /opt/panelrender-venv Python interpreter, gated on the /beta/design ZFS mount and run at low priority. It maintains state and locking files in /beta/design/PanelWebcache.

## Facts
- Command run via terminal tool: ssh pve.root, workdir /Volumes/www, timeout 30s, exit_code 0, duration 307ms
- Unit file /etc/systemd/system/panelrender.service: Description=Refresh panel gallery previews and manifest
- Unit has RequiresMountsFor=/beta/design and After=zfs-mount.service
- Service Type=oneshot, ExecStart=/opt/panelrender-venv/bin/python /opt/panelrender/render_panels.py, Nice=10, IOSchedulingClass=idle
- /opt contains: idstower_2.6.0_backup_2025-01-23_12_14_21, pihole, piavpn-manual, znapzend-0.23.2, elasticsearch, Synergy, java, confluence-cli, panelrender, fscrawler, panelrender-venv, arm-chroot, docmost, google, litellm, containerd, hostedapp, plane
- /beta/design/PanelWebcache contains .scanner.lock and .render-state.json
- No matches printed for /root/*venv* or /root/.*venv*

## Concepts
- systemd oneshot service
- ZFS mount dependency
- RequiresMountsFor
- Python virtualenv
- panel gallery preview rendering

## Files
- `/etc/systemd/system/panelrender.service`
- `/opt/panelrender/render_panels.py`
- `/opt/panelrender-venv/bin/python`
- `/beta/design/PanelWebcache/.render-state.json`
- `/beta/design/PanelWebcache/.scanner.lock`

_Importance: 4 · Confidence: 1_
