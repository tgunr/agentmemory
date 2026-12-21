---
type: file_edit
title: Patched uv-printing skill with optics GUI and packaging notes
description: Updated references/perforated-mask-optics.md with Tkinter integration and PyInstaller guidance
resource: agentmemory://observation/obs_mskssvsb_c1965f9f6e8f
tags: ["skill documentation patch", "Tkinter GUI mask editor", "unit-aware slider conversion", "re-entrancy guard", "auto-apply UX", "PyInstaller hiddenimports", "macOS app verification", "optics optimum computation", "file_edit"]
timestamp: 2026-08-08T20:00:15.847649+00:00
source: agentmemory
session_id: 20260808_125857_de0ebf
importance: 5
confidence: 1
---
# Summary

A skill documentation patch added practical guidance for wiring computed mask-optimum values into a Tkinter mask editor and for packaging that editor with PyInstaller on macOS. The notes emphasize avoiding partial-criteria overwrites, unit-aware slider updates, re-entrancy protection, and a safer auto-apply default, plus a specific hidden-import fix and runtime verification path.

## Facts
- Skill 'uv-printing' file references/perforated-mask-optics.md was patched with one replacement adding sections after the self-contained formulas note.
- The new Tkinter GUI mask editor pattern documents criteria fields: sensor width mm, focal length with 0 meaning preset full zoom range, f-number with 0 meaning preset pair, sensor resolution W px, min wall mm, and ghost min px; a Preset dropdown such as axis-p5655 fills sensor/resolution and supplies focal/f-number lists when focal is 0.
- Incomplete criteria must not overwrite sliders: if only focal is entered without f-number or no preset, show a hint and return instead of writing hole_var or spacing_var from a partial computation.
- Unit-aware application converts computed mm values to the editor display unit before setting sliders: inch = mm/25.4 and px = mm*PX_PER_MM.
- Slider writes use a re-entrancy guard with an _applying flag and _suppress_refresh to prevent trace callbacks from re-triggering recompute or infinite preview refresh.
- Auto-apply defaults to off because computing on launch with root.after(200, compute) can silently overwrite manual defaults such as 0.25/0.4 mm with the lens optimum; auto-apply should fire only on explicit button press or preset selection.
- PyInstaller note: if lens_optics is imported inside try/except ImportError, PyInstaller will not auto-detect it, so add hiddenimports=["lens_optics"] and keep pathex=[SCRIPTS]; missing module causes build/run but panel shows "lens_optics.py not found — panel disabled" and HAS_LENS_OPTICS=False at runtime.
- End-to-end GUI verification: launch packaged app with open output/CameraGrid.app, confirm process stays alive, and check auto-computed slider values match optics module, e.g. P5655 full-range yields hole 0.7238 and spacing 1.0238 mm; use macOS log show --predicate 'process == "CameraGrid"' to check for Python tracebacks while ignoring benign ViewBridge/CoreSpotlight noise.

## Concepts
- skill documentation patch
- Tkinter GUI mask editor
- unit-aware slider conversion
- re-entrancy guard
- auto-apply UX
- PyInstaller hiddenimports
- macOS app verification
- optics optimum computation

## Files
- `references/perforated-mask-optics.md`
- `scripts/perforated_mask_app.py`

_Importance: 5 · Confidence: 1_
