---
type: Fact
title: # Using borax for wood engraving

source: hermes
session_id: local-750b362a5b059
description: # Using borax for wood engraving

source: hermes
session_id: local-750b362a5b059d068ee34010b6c9aaff623bfb362ca43f4f79824182d2ddafdc
resource: hermes://session/local-750b362a5b059d068ee34010b6c9aaff623
resource: agentmemory://memory/mem_mxirx07m_fec38e311472
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/Designs/Laser"]
timestamp: 2026-12-11T09:18:26.320Z
source: agentmemory
strength: 7
---
# Content

# Using borax for wood engraving

source: hermes
session_id: local-750b362a5b059d068ee34010b6c9aaff623bfb362ca43f4f79824182d2ddafdc
resource: hermes://session/local-750b362a5b059d068ee34010b6c9aaff623bfb362ca43f4f79824182d2ddafdc

# Conversation

- **Session ID:** `local-750b362a5b059d068ee34010b6c9aaff623bfb362ca43f4f79824182d2ddafdc`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-09T08:59:46Z
- **Ended:** 2026-12-10T14:57:33Z
- **Messages:** 4
- **CWD:** `/Volumes/projects/Designs/Laser`
- **Tokens:** 24908 in / 3067 out

---

### 👤 User — 2026-12-09T09:00:52Z

Explain how to use Borax on wood for engraving or etching

### 🤖 Assistant — 2026-12-09T09:02:06Z

## What borax actually does to wood

Borax (sodium tetraborate, Na₂B₄O₇·10H₂O) is used on wood in two distinct ways:

1. **As a laser-engraving coating** — the common "borax method." You paint on a supersaturated solution, let it dry, and laser the wood. The dried borate crystals absorb 450 nm (diode) laser energy much more strongly than bare wood, so the beam couples heat into the surface instead of scattering, and the residue excludes oxygen. Net effect: darker, more even engraving at lower power or higher speed, with less flare, less charring of the surrounding area, and reduced risk of flame on thin stock or plywood.
2. **As a heat-darkening agent** — brushed on and then heated (heat gun, iron, or torch pass), borax reacts with wood sugars/lignin to give a warm brown-amber tone. It's a finishing trick, not a real etch.

The instructions below are for the laser version, which is what most people mean.

## Recipe

- **Mix:** 1 part borax to ~8–10 parts water by weight (roughly 1 tbsp borax per 250 ml / 1 cup of hot water). Hot water dissolves it; it will recrystallize as it cools, so keep it warm while applying or use a slightly weaker ratio.
- **Consistency:** supersaturated is fine but not required. A too-strong solution leaves a chalky white crust that speckles the engraving; a too-weak one does almost nothing.
- Optionally add a drop of dish soap to improve wetting on oily woods.

## Procedure

1. **Prepare the surface.** Sand to 220–320 grit. The coating follows the grain and any scratches exactly, so defects get amplified.
2. **Mask off everything you don't want coated.** The coating changes tone wherever it lands.
3. **Apply thinly and evenly** with a foam brush or rag. One or two light coats, not a puddle. Wipe off excess.
4. **Dry completely** — air-dry 20–60 min, or a few minutes with a hair dryer on low. Damp wood warps, smokes, and gives inconsistent results.
5. **Engrave.** Start from your normal settings, then:
   - Reduce power ~20–40%, or increase speed ~20–30%, as a starting point.
   - Run a small test matrix (power × speed × lines/mm) on an offcut of the *same* wood. Dose response is steep and species-dependent.
   - Air assist on low; high air blows the crystals away before they can do their job.
6. **Clean up.** Rinse or wipe with a damp cloth. The residue is water-soluble. Dry the piece immediately and apply finish, since borax-treated wood can raise grain slightly. A light sand with 400 grit after engraving clears white haze from unburned areas.

## Wood-specific notes

| Wood | Behavior |
|---|---|
| Plywood / birch | Biggest improvement; helps even out glue-layer inconsistency |
| Pine, basswood | Strong darkening; watch for grain-direction banding |
| Oak | Tannins + borax can go blotchy/very dark; test first |
| Walnut, cherry | Modest gain; the wood is already dark |
| MDF | Works, but the borax mostly adds smoke control, not contrast |

## Safety and caveats

- **Borax dust is an irritant** and is reproductively toxic at high chronic exposure. Wear an N95 when mixing dry powder, ventilate, and don't let it build up on shop surfaces. Keep it away from pets and children, and don't use it on items that contact food.
- **Still use laser ventilation and eye protection.** The coating reduces flame risk but does not eliminate fumes; burning wood plus borates still produces smoke.
- It will leave a visible residue on unengraved areas if you don't clean up, and it can inhibit some finishes (water-based poly especially) if not fully rinsed
