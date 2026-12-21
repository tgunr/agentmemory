---
type: file_edit
title: Add textmetrics fallback for OpenSCAD text size calculation
description: Guard against undefined textmetrics() in experimental-disabled OpenSCAD builds
resource: agentmemory://observation/obs_mssyerkl_f0c1975558f3
tags: ["OpenSCAD", "textmetrics", "is_undef guard", "experimental builtin fallback", "defensive geometry sizing", "divide-by-zero guard", "file_edit"]
timestamp: 2026-08-14T12:59:24.305901+00:00
source: agentmemory
session_id: 20260814_074410_c9b83a
importance: 5
confidence: 1
---
# Summary

Fixed a robustness bug in an OpenSCAD cup/text module where the experimental textmetrics() builtin can return undefined, propagating `undefined` into the computed text size and breaking geometry. The patch adds is_undef guards on both the function reference and call, falls back to a 0.6em glyph-width estimate, and guards against a zero measured width. This ensures the module always produces valid geometry regardless of OpenSCAD build configuration.

## Facts
- patched /private/tmp/base_text_orig.scad (mode=replace), lint skipped as no linter for .scad files
- textmetrics() is an EXPERIMENTAL builtin disabled by default in many OpenSCAD builds and returns undef when unavailable, poisoning the text size and cup render with `undefined`
- Previous code: _text_1_size = text_size > 0 ? text_size : let(sample_text_1_width = textmetrics(text=_text_1_text, size=5, font=text_font).size.x) 5*maxTextWidth/sample_text_1_width
- New code checks both is_undef(function textmetrics(text="", size=5, font=text_font)) and is_undef(textmetrics(...))
- Fallback estimate uses 0.6 * len(_text_1_text) * 5 (approx 0.6em glyph width)
- If sample_text_1_width == 0, size defaults to 5 to avoid divide-by-zero
- Changed text near line 68 of the file, before the `if (text_line1_enabled)` block using color(env_colour(color_wallcutout))

## Concepts
- OpenSCAD
- textmetrics
- is_undef guard
- experimental builtin fallback
- defensive geometry sizing
- divide-by-zero guard

## Files
- `/private/tmp/base_text_orig.scad`

_Importance: 5 · Confidence: 1_
