---
type: CommandRun
title: Probe Python 3.14 for image/CAD library availability
description: Checked importlib.util.find_spec for PIL, numpy, cv2, scipy, skimage, shapely, ezdxf, matplotlib
resource: agentmemory://observation/obs_mx99o7nl_bbc939f80ad1
tags: ["Python environment dependency check", "importlib.util.find_spec", "missing Python packages", "image processing libraries", "CAD/DXF libraries", "Homebrew Python 3.14", "commandrun"]
timestamp: 2026-12-04T17:37:48.993616+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 4
confidence: 1
---
# Summary

Probed the Homebrew Python 3.14 environment to determine which imaging, geometry, and CAD libraries are usable. Only numpy is present, so any script relying on PIL/cv2/scipy/skimage/shapely/ezdxf/matplotlib will require installing those dependencies or switching to a different interpreter/venv.

## Facts
- Interpreter used: /opt/homebrew/bin/python3 (sys.executable resolves to /opt/homebrew/opt/python@3.14/bin/python3.14)
- Installed: numpy = True
- Not installed: PIL, cv2, scipy, skimage (scikit-image), shapely, ezdxf, matplotlib
- Command exit code 0, duration 970 ms, no error
- Command was auto-approved under a previously saved "always" approval for script execution via -c flag

## Concepts
- Python environment dependency check
- importlib.util.find_spec
- missing Python packages
- image processing libraries
- CAD/DXF libraries
- Homebrew Python 3.14

## Files
- `/opt/homebrew/bin/python3`
- `/opt/homebrew/opt/python@3.14/bin/python3.14`

_Importance: 4 · Confidence: 1_
