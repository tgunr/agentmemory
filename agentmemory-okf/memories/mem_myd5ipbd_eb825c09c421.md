---
type: Fact
title: 64W Diode Laser Glass Cutting — Abacus ChatLLM session, 2026-05-25
source: abacu
description: 64W Diode Laser Glass Cutting — Abacus ChatLLM session, 2026-05-25
source: abacus | session: abacus:c5bfb6ad1 | date: 2026-05-25 | messages: 4
deployment: ChatLLM Deployment (8c5cbe314) | abacus_proje
resource: agentmemory://memory/mem_myd5ipbd_eb825c09c421
tags: ["abacus", "conversation", "chatllm", "abacus-session:c5bfb6ad1", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:32:16.960Z
source: agentmemory
strength: 7
---
# Content

64W Diode Laser Glass Cutting — Abacus ChatLLM session, 2026-05-25
source: abacus | session: abacus:c5bfb6ad1 | date: 2026-05-25 | messages: 4
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, XAI_GROK_4_3_THINKING
raw: ~/data/abacus-export/raw/c5bfb6ad1.json | transcript: /home/davec/data/abacus-export/normalized/markdown/c5bfb6ad1.md
record-sha256: d1d17c9c f1051943 ff2e4df2 90d5a5ae c36a5e7d c3c9cc55 6e5a6b70 2f05baae | content-sha256: c0e21dd8 43b0915d 86518826 a49216ca 9aaa8e98 abe221d0 65e7dd3b 1ea5888b
USER [2026-05-25 14:04:05]: Will a 64 W diode laser cut through clear glass onto stock? I'm trying to use the laser to melt powder coating paint and the fan keeps blowing the paint out.

ASSISTANT [2026-05-25 14:04:33]: **No, a 64 W diode laser will not cut through clear glass** (or effectively interact with it in a meaningful way for cutting or melting material behind it).

Diode lasers (typically 450 nm blue light) pass straight through transparent materials like clear glass or clear acrylic because the material does not absorb that wavelength. The light transmits through without generating enough heat to cut, melt, or engrave the glass itself. Multiple sources confirm this limitation:

- Diode lasers cannot cut glass, clear acrylic, stone, ceramic, or metals.
- One workaround sometimes mentioned for *engraving* on glass is placing an opaque layer (like black paint or paper) *behind* the glass so the laser heats that layer and marks the glass surface indirectly—but this does not allow cutting through the glass or affecting material on the other side.

Even at 64 W (a relatively high power for a diode laser), the fundamental physics of wavelength absorption prevents it from working on clear glass. CO₂ lasers (far-infrared wavelength) are the type that can handle clear glass and acrylic effectively.

### Your Powder Coating Issue
The fan (likely the air assist or exhaust fan) blowing away the loose powder coating paint is a very common problem. Powder coatings are fine, loose particles that get easily displaced by any airflow before the laser can heat and melt/fuse them properly.

**Quick suggestions to try:**
- Turn off or greatly reduce the air assist (many machines allow this per layer or job). Air assist is great for cutting wood/acrylic to clear smoke/debris, but it works against you with loose powders.
- Apply the powder differently: Use a light binder, spray adhesive, or even a thin layer of clear tape/masking to hold the powder in place temporarily.
- Lower the fan speed or use a more enclosed setup with minimal airflow over the work area.
- Test with very low power + slow speed + multiple passes to melt the powder without disturbing it.
- Consider a different approach altogether (e.g., pre-applying the powder coating via traditional methods and then using the laser only for selective removal or marking).

If you're trying to laser *through* the glass onto the powder-coated stock below, the glass will block the beam entirely.

Would you like recommendations for alternative methods, settings ideas, or safer ways to handle powder coating with a diode laser?

USER [2026-05-25 14:05:35]: Your misunderstanding. I'm saying lay the glass plate over the powder coating and use the laser to melt the coating as if the glass was not there

ASSISTANT [2026-05-25 14:05:47]: **Got it—thanks for the clarification.** You're placing a clear glass plate *on top* of the powder-coated stock as a protective cover, then running the 64 W diode laser *through* the glass to melt the powder coating underneath (while the glass blocks the fan from blowing the loose powder away).

### Will the laser work through the glass?
**Yes**, in principle. Clear glass is transparent to the ~450 nm blue wavelength that diode lasers use, so the beam should pass through the glass with relatively little absorption and reach the powder coating below. The glass itself should remain largely unaffected (no cutting or significant engraving on the glass).

The powder coating (being opaque and typically dark-colored) should absorb the laser energy and heat up/melt, just as it would without the glass.

### Important caveats and practical considerations
- **Focus adjustment is critical**: The laser must be focused on the *powder coating surface*, not on top of the glass. Measure the thickness of your glass plate and raise the material (or adjust the Z-axis/focus) by that amount so the focal point lands on the powder. If the beam is focused on the glass surface instead, you'll get poor results or just a faint mark on the glass.
- **Power loss and reflections**: Some energy will be lost to surface reflections at the glass-air interfaces (typically 4–8% per surface). You may need slightly higher power, slower speeds, or more passes than you would without the glass.
- **Heat and cracking risk**: The glass can trap heat. Rapid or uneven heating might cause the glass to crack. Start with conservative settings and monitor closely.
- **Air assist/fan**: With the glass in place, you can (and probably should) turn the air assist **off** or set it very low. The glass already protects the powder from being blown away.
- **Glass cleanliness and flatness**: Any dust, fingerprints, or uneven contact between the glass and powder can cause inconsistent results or scatter the beam.

### Recommended starting approach
1. Test on scrap material first.
2. Place the glass flat and secure it so it doesn't shift.
3. Focus the laser on the powder layer (account for glass thickness).
4. Use **low or zero air assist**.
5. Try high power (80–100%), very slow speed, and multiple passes.
6. Watch for the powder melting/fusing without disturbing the glass.

This setup is a clever workaround for containing loose powder. Many people use similar transparent covers (glass or clear acrylic) for exactly this reason with diode lasers.

Would you like help with suggested starting settings, focus tips for your specific machine, or alternative ways to hold the powder in place?
