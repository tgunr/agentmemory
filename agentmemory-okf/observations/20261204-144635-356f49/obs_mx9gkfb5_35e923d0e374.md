---
type: CommandRun
title: SSH probe of remote /beta/design tree and panelrender timer
description: Swept layout of design files and systemd/cron render hooks on 10.1.2.1
resource: agentmemory://observation/obs_mx9gkfb5_35e923d0e374
tags: ["systemd timer services", "cron job inspection", "Affinity Designer .afdesign files", "DXF export and SVG/CRV vector formats", "SSH remote filesystem exploration", "design asset library organization", "commandrun"]
timestamp: 2026-12-04T20:50:49.601963+00:00
source: agentmemory
session_id: 20261204_144635_356f49
importance: 6
confidence: 1
---
# Summary

An SSH probe of the remote design server 10.1.2.1 mapped where the panel artwork actually lives: the animals-nature panels are under /beta/design/animals-nature/panels/lotus_flower rather than the by_format view path, with mixed Affinity .afdesign, SVG, and CRV/CRV3D source variants. The presence of panelrender.service plus panelrender.timer and absence of cron entries suggests the render pipeline is scheduled by systemd. This establishes file locations and the scheduler for subsequent panel rendering work.

## Facts
- SSH command run as root@10.1.2.1 with BatchMode=yes and ConnectTimeout=8, workdir /Volumes/www, tool timeout 40s, completed successfully in 780ms with exit code 0.
- /beta/design/_views/by_format/dxf exists with 15 entries: toys-models, animals-nature, people-portraits, texas-regional, yard-garden, misc, furniture, holidays, _archive, library, signs-text, workshop-jigs, bundles, home-decor, jewelry.
- /beta/design/_views/by_format/dxf/animals-nature/panels does not exist.
- /beta/design/animals-nature/panels/lotus_flower exists with 14 entries: loto_middle.afdesign, lotus_right_orig.svg, lotus.afdesign, lotus_left_orig.svg, loto_right.svg, loto_outline_middle.svg, lotou_outline_middle.afdesign, loto_left_repaired.svg, loto_left.svg, lotus.afdesign~lock~, lotus_middle_orig.svg, lotus_middle.crv, loto_middle_original.svg, lotus_flower.crv3d.
- /beta/design/_views/by_format/dxf/library exists with 4 subentries (art, new, misc, dxf); /beta/design/library/dxf has 663 entries including preview PNGs, colorized.dxf files, and print PNGs.
- /beta/design/Art exists with 11 entries: JPG, c13.afdesign, DXF, 84-running-wild-horses-metal-wall-art-4.jpg, 0036.svg, collection.save, PNG, monsterypodkladki.png, puppylove.jpg, WEBP, SVG.
- /etc/systemd/system contains panelrender.service and panelrender.timer; /etc/cron.d is empty and the root crontab has no lines mentioning panel or design.

## Concepts
- systemd timer services
- cron job inspection
- Affinity Designer .afdesign files
- DXF export and SVG/CRV vector formats
- SSH remote filesystem exploration
- design asset library organization

## Files
- `/beta/design/animals-nature/panels/lotus_flower`
- `/beta/design/_views/by_format/dxf/animals-nature/panels`
- `/beta/design/library/dxf`
- `/beta/design/Art`
- `/etc/systemd/system/panelrender.service`
- `/etc/systemd/system/panelrender.timer`

_Importance: 6 · Confidence: 1_
