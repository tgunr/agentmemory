---
type: FileRead
title: Product-line organization reference loaded from project-new skill
description: references/product-line-organization.md — directory structure, SKU rules, catalog/settings templates
resource: agentmemory://observation/obs_mxi1w3er_baff377468ad
tags: ["product line organization", "SKU-based directory structure", "catalog registry", "work to deliverables promotion", "settings.md known-good parameters", "fileread"]
timestamp: 2026-12-10T21:09:55.395517+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

Loaded the product-line organization reference document from the project-new skill. It defines a directory convention for projects holding many products (laser/UV-printed goods, CNC signs, kits), with SKU as the unit of work, category as top level, and promotion from work/ to deliverables/. Includes catalog.md and settings.md templates and status flow.

## Facts
- Reference file path: references/product-line-organization.md, skill name: project-new
- Structure: assets/ (reusable inputs), work/ (per-product design), deliverables/ (production-ready per SKU), notes/ (brief, catalog, settings), archive/ (retired whole dirs)
- One directory per SKU, slugged lowercase-hyphen, e.g. Kids/memory-animals
- Category vocabulary must be fixed before folder creation and recorded in notes/catalog.md; new category gets a catalog row first
- Variants are suffixes (-2in, -3in, -matte); attributes (theme, size, material, colorway, status) are metadata in catalog row keyed by SKU code, not path segments
- work/ to deliverables/ is a promotion not a copy; product done when machine files sit in deliverables with README.md making run reproducible
- assets/ holds only reusable material; per-product source art stays with product; archive whole directories only
- Generated outputs (*.gcode, *.stl) gitignored; vector and print sources tracked
- catalog.md shape: Category vocabulary table (Category, Prefix, In use) + Products table (SKU, Product, Category, Path, Status, Variants)
- Status flow: idea → designing → cutting → printing → done → archived
- settings.md: one table per process (laser: material, thickness, power, speed, passes, focus; UV print: substrate, primer, white layer, resolution, cure); known-good only after worked twice, record product SKU next to reused setting

## Concepts
- product line organization
- SKU-based directory structure
- catalog registry
- work to deliverables promotion
- settings.md known-good parameters

## Files
- `references/product-line-organization.md`

_Importance: 5 · Confidence: 1_
