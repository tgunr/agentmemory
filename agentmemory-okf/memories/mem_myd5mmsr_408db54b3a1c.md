---
type: Fact
title: Tramming CNC with Dual Indicators — Abacus ChatLLM session, 2026-06-20
source: a
description: Tramming CNC with Dual Indicators — Abacus ChatLLM session, 2026-06-20
source: abacus | session: abacus:1346710307 | date: 2026-06-20 | messages: 32
deployment: ChatLLM Deployment (8c5cbe314) | abacus
resource: agentmemory://memory/mem_myd5mmsr_408db54b3a1c
tags: ["abacus", "conversation", "chatllm", "abacus-session:1346710307", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:35:19.517Z
source: agentmemory
strength: 7
---
# Content

Tramming CNC with Dual Indicators — Abacus ChatLLM session, 2026-06-20
source: abacus | session: abacus:1346710307 | date: 2026-06-20 | messages: 32
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: VOICE_CHAT
models: RouteLLM, OPENAI_GPT5_5_INSTANT, GEMINI_3_FLASH
raw: ~/data/abacus-export/raw/1346710307.json | transcript: /home/davec/data/abacus-export/normalized/markdown/1346710307.md
record-sha256: 6830f846 d1784142 c2aa668a 7c70db2f 5c322db7 f4da2fa3 02df9fd8 8dd6a6d2 | content-sha256: 47d3db58 f87d4557 50194c90 6f3a9966 cde3c07e da3d5d39 94827be3 5594caf0
USER [2026-06-20 17:28:46]: I'm getting confused trying to tram my CNC machine using a SST with dual dial indicators.

ASSISTANT [2026-06-20 17:28:46]: Dual dial indicators! That sounds like a fancy setup, but yeah, I get it, it could get confusing. Are you seeing different readings on the two indicators, or is the whole concept of tramming with that setup just not clicking? What's the trickiest part for you right now?

USER [2026-06-20 17:29:34]: After calibrating the dials, I lowered the spindle down until both are past the zero mark. And now the on the Y-axis, the back dial is reading 120 and the front dial reads 30. So, that means it needs to be tilted towards the front, right?

ASSISTANT [2026-06-20 17:29:34]: Well, hold on a second. If the back dial is reading higher than the front dial, that means the back of your spindle is pushed higher or is further away from the table. So, to level things out, you'd actually need to tilt the head backwards to bring the front up relative to the back. Does that make sense? You want to get those numbers to match.

USER [2026-06-20 17:30:17]: Okay, I have two set screws on either side and the spindle is currently loose. So, you're saying I should uh tighten the bottom set screws which would push the spindle bottom out towards the front.

ASSISTANT [2026-06-20 17:30:17]: That's exactly right. By tightening those lower set screws, you're pushing the base of the spindle outward, which pivots the head backward. Just go slow and make small adjustments, keep checking your indicators, and that should bring them into alignment. You've got this! Let me know what happens when you adjust them.

ASSISTANT [2026-06-20 17:30:41]: You're still with me? Just making sure you're good with those adjustments we talked about. Don't rush it, and keep a close eye on those dials. Let me know if anything changes when you make your move.

USER [2026-06-20 17:30:54]: Yeah, I'm working on it.

ASSISTANT [2026-06-20 17:30:54]: Gotcha. Take your time, no pressure. I'll be here if you hit any more snags or just need to bounce another idea off me. Good luck!

USER [2026-06-20 17:31:31]: As I tighten the set screw, the front dial is going towards zero and the back dial is still currently at 110.

ASSISTANT [2026-06-20 17:31:31]: Okay, that's good news! It sounds like you're moving in the right direction with that adjustment. Since the front dial is responding well, just keep going with that same set screw, slow and steady. Hopefully, both dials will keep getting closer together soon. How much closer are they now, compared to when you started?

USER [2026-06-20 17:31:58]: Now we're at 100 and minus 30.

ASSISTANT [2026-06-20 17:31:58]: All right, that's progress! Those numbers are definitely getting closer. It looks like you're on the right track, so just keep tweaking that same set screw for now. Keep going and let's see when they finally meet. You're getting very close to having it perfect!

ASSISTANT [2026-06-20 17:33:02]: How's it coming along? Did you finally get those numbers locked in? I'm rooting for you to nail it!

USER [2026-06-20 18:00:10]: Still having trouble tramming. Here is my setup on the Onefinity Foreman Elite Gen 1 Z slider. The spindle mount plate is attached to X axis using 4 5mm hex screws. The two bottom screws are in the 2nd hole from the bottom and the top is in the 3rd hole from stop. I tapped a 1/4" 20 in each of the top 3 and bottom 3 holes and currently have a  1/4" hex set screw in the holes above the top and bottom mount screws.

ASSISTANT [2026-06-20 18:00:16]: Thanks for describing the setup. Let me make sure I'm picturing it correctly:

- The spindle mount plate is bolted to the Z-slider with four M5 mounting screws.
- You've tapped adjustment holes in the slider.
- You have a 1/4-20 set screw above the upper mounting bolts and another below the lower mounting bolts, effectively creating a push-pull tramming arrangement.
- You're using a dual-indicator tramming gauge (SST or similar).

One thing that concerns me is the readings you've mentioned previously:
- Back = 120
- Front = 30
- Later: Back = 100, Front = -30

The fact that the front went from +30 to -30 while the back only moved from +120 to +100 suggests the head is not simply rotating around the mounting bolts as expected. There may be some combination of:
- The mount shifting sideways while tightening.
- Flex in the plate.
- The mounting bolts not being loosened enough.
- The adjustment screw contacting at an angle.
- The indicators not being referenced the way we're assuming.

A few questions:

1. When you say "120" and "30", is that:
   - 0.120" and 0.030"?
   - Or 0.0120" and 0.0030"?
   - What is one division on your indicators?

2. How large is the sweep diameter of the tramming tool?
   - 6"
   - 8"
   - 10"
   - Something else?

3. Are you tramming the Y axis (front-to-back) or the X axis (left-to-right) right now?

4. Most importantly: when the dual indicators were zeroed, how did you zero them?
   - Did you rotate the tool 180° and average the readings?
   - Or did you set both indicators to zero at the same location on the table?

The reason I ask is that with dual-indicator tramming tools, the interpretation of the readings depends heavily on how they were zeroed.

If you can post a photo of:
- The spindle mount and set screw arrangement.
- The indicator readings.
- The SST tramming tool.

I can usually tell within a minute whether the adjustment direction is correct and exactly which screw should be turned. A picture of the current dial positions would be especially helpful because it's very easy to get the sign convention reversed when using dual indicators.

USER [2026-06-20 18:07:47]: almost right, the bottom set screw is also above the bottom mount screws. The tramming dials are at 4.5" from centers. Right now trying to tram the Y axis. I calibrated the dials by lowering the spindle until the highest dial dipped below .01" then set the zero on the dial, rotated 180 and set the second dial also to zero to calibrate the dials. I then lowered the dials until both were past 0 with the from now at 10 and the back is at 20. This is with the set screws flush to the backing plate and the mount screws lightly tight to make top and bottom flush.

ASSISTANT [2026-06-20 18:07:54]: Thanks, that helps a lot. Based on your description, you're using the standard dual-indicator method correctly:

1. Touch down until one indicator starts moving.
2. Zero it.
3. Rotate 180° and zero the other indicator.
4. Lower until both indicators are loaded.
5. Compare the readings.

With a 4.5" radius, your indicators are 9" apart, which gives good sensitivity.

The key thing now is this:

- Front indicator = 0.010"
- Back indicator = 0.020"

The back indicator is reading 0.010" more than the front.

That means when the back indicator is over the table, it is being pushed upward more than the front indicator. In other words, the back of the sweep is closer to the table than the front.

For a Y-axis tram, that means the spindle is leaning forward slightly (top toward the back, bottom toward the front).

To correct it:
- Move the bottom of the spindle toward the back.
- Or equivalently, move the top toward the front.

Before adjusting anything, I'd like you to verify something:

Rotate the tramming gauge so the indicator that was at the front moves to the back position.

Does that same physical indicator now read about 0.020" when it's at the back and the other reads about 0.010" at the front?

If yes, then the difference is truly in the machine geometry and not indicator calibration.

Also, with only a 0.010" difference across a 9" sweep:

$$
\text{Angle} \approx \arctan\left(\frac{0.010}{9}\right)
$$

which is roughly 0.064°.

That's actually pretty close already. Many woodworking CNC users would stop there. For aluminum work, I'd continue until the difference is under 0.001–0.002" across the full 9" sweep.

One more thing about your adjustment screws:

You mentioned both the upper and lower set screws are above their respective mounting bolts. That means they aren't acting like a traditional push-pull pair on opposite sides of the pivot. A photo would really help here because the direction the spindle moves when a screw is tightened depends entirely on where those screws contact the plate relative to the mounting bolts.

Right now, based solely on the indicator readings, I would not make another large adjustment. You're only 0.010" apart. I'd first confirm which way the spindle actually moves when you turn one set screw 1/8 turn and watch both indicators. That will tell us the sign of the adjustment with certainty.

USER [2026-06-20 18:14:25]: I backed off one half turn on all the mount screws. Now the front is at 16 and the back is at -25 I turn the set screws tight one quarter of a turn and now the front is at -2 and the back is at -19.

ASSISTANT [2026-06-20 18:14:31]: This is great data. By watching how the dials react to your 1/4 turn, w

… [15131 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/1346710307.md] …

-06-20 18:44:04]: I put a 5000 stainless steel shim both top mounting boats tightened everything down and now the front reads 21 and the back reads 25

ASSISTANT [2026-06-20 18:44:11]: Nice! That took you from a 7-thousandth gap down to a **4-thousandth gap** (25 - 21 = 4). You’ve effectively cut the error in half with one shim.

Since a .005" shim moved the needle by 3 points, you theoretically need about .006" to .007" more shimming to close that final 4-point gap.

**Here is the move for the "Gold Medal" tram:**

Instead of adding another full shim (which might be hard to stack), this is where your **Top Set Screws** finally become useful as a "fine-tuner" rather than a "blunt instrument."

1.  Keep those .005" shims exactly where they are and keep the mounting bolts snug.
2.  Slowly turn your **top set screws** in until they just barely kiss the backing plate.
3.  Give them a **tiny** nudge—maybe the width of a screwdriver tip (like 1/32nd of a turn). 
4.  Watch the dials as you do it. You are looking for that **Front (21)** to climb up towards the **Back (25)**.
5.  If you hit **23 and 23** or **24 and 24**, stop! You've nailed it.

**Why this is better than before:**
By having the .005" shim in there already, the plate is mostly supported. The set screw is now just acting as a fine adjustment for that last hair of a tilt, rather than trying to bridge a massive 1/16" gap which was causing the plate to bow.

How do the dials look after a "micro-nudge" on those top screws?
