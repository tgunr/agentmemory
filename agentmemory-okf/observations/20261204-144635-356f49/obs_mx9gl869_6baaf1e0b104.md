---
type: CommandRun
title: Remote panelrender systemd and DXF directory inspection
description: Checked service/timer definitions and design archive layouts over SSH
resource: agentmemory://observation/obs_mx9gl869_6baaf1e0b104
tags: ["systemd oneshot service", "systemd timer", "SSH remote file inspection", "panelrender preview refresh", "DXF archive directory structure", "zfs mount dependency", "commandrun"]
timestamp: 2026-12-04T20:51:27.009954+00:00
source: agentmemory
session_id: 20261204_144635_356f49
importance: 6
confidence: 1
---
# Summary

A remote read-only inspection confirmed the panelrender hourly refresh workflow is backed by a oneshot systemd service and timer that requires /beta/design to be mounted. The inspection also mapped several DXF design archive directories, showing mixed asset types and a large library of colorized DXF files.

## Facts
- Ran a terminal command with timeout 30 and workdir /Volumes/www using SSH BatchMode=yes and ConnectTimeout=8 as root@10.1.2.1; it exited 0 in 455 ms with no error.
- Inspected /etc/systemd/system/panelrender.service: Type=oneshot, RequiresMountsFor=/beta/design, After=zfs-mount.service, Nice=10, IOSchedulingClass=idle, ExecStart=/opt/panelrender-venv/bin/python /opt/panelrender/render_panels.py.
- Inspected /etc/systemd/system/panelrender.timer: OnCalendar=hourly, Persistent=true, Unit=panelrender.service, WantedBy=timers.target.
- /beta/design/_views/by_format/dxf/home-decor exists and contains 7 entries: new, misc, plasma, seperatorler, laser, etsy, boxes.
- /beta/design/SEPERATORLER exists with 282 entries, including E0010133.dxf, wood-cup-stand-wall, Seperatorler 3.jpg, Seprt.dxf, decorative-cnc-new, motif-designs-new-250-pieces, floral-decoration, and PDF/CDR/DXF/SVG/PNG/JPG assets.
- /beta/design/home-decor/seperatorler exists with 47 entries; visible entries include allah_designs, ferforje_leme_eim png, agaclar_eperator pdf, motif_designs_new_250_pieces, perforated_iron, cnc_models, 1000_model, 3d_separators_d, lami_eri dxf_zmler, wall_decoration_g, and 3d_wall_decoration_shelves_alt.
- /beta/design/_views/by_format/dxf/animals-nature exists with 6 entries: floral, etsy, laser, animals, new, plasma.
- /beta/design/_views/by_format/dxf/library/dxf exists with 63 entries named colorized DXF files such as 1072_colorized.dxf, 105_colorized.dxf, and 100_colorized.dxf.

## Concepts
- systemd oneshot service
- systemd timer
- SSH remote file inspection
- panelrender preview refresh
- DXF archive directory structure
- zfs mount dependency

## Files
- `/etc/systemd/system/panelrender.service`
- `/etc/systemd/system/panelrender.timer`
- `/beta/design/_views/by_format/dxf/home-decor`
- `/beta/design/SEPERATORLER`
- `/beta/design/home-decor/seperatorler`
- `/beta/design/_views/by_format/dxf/animals-nature`
- `/beta/design/_views/by_format/dxf/library/dxf`

_Importance: 6 · Confidence: 1_
