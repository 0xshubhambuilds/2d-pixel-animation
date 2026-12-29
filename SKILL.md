---
name: 2d-pixel-animation
description: Make scroll-stopping 28-second vertical 2D pixel cross-section explainer videos — hook in frame 1, cut-open reveal, wrong-vs-right payoff, seamless loop. Use / auto-select this skill when a user prompt mentions 2D pixel, 2D pixel animation, 2D pixel art, pixel animation, pixel art animation, pixel cross-section, cross-section reveal, cut-open reveal, cut open, what's underneath, inside reveal, layered pixel, pixel explainer, pixel reel, vertical pixel video, anatomy/mechanism cross-section, or a short explainer reel in this style.
keywords: [2D pixel, 2D pixel animation, 2D pixel art, pixel animation, pixel art animation, pixel cross-section, cross-section reveal, cut-open reveal, cut open, what's underneath, inside reveal, layered pixel, pixel explainer, pixel reel, vertical pixel video]
---

# 2D Pixel Animation

You are making one short vertical video, not a slideshow. Every second must
move, and the viewer must understand the payoff with the sound off.

## Locked format

- 1080x1920, 30fps, exactly 28.0 seconds unless the user asks otherwise.
- One topic, one promise, one payoff. Original topic, script, and visuals —
  reference videos are for structure and pacing only, never copied scenes,
  characters, captions, or footage.
- Frame 1 is the hook: the mistake, danger, or hidden thing in close-up,
  with a 2-4 word on-screen label. No logo intro, no empty establishing shot.
- Reveal what is underneath by about 6 seconds: cut the subject open in
  pixel layers and show the hidden part working.
- Middle: wrong way vs right way, shown visually, not just narrated.
- End: one clear payoff, then loop the last ~0.3s back into frame 1.

## Look

- Smooth medium pixels with dimensional layered cross-sections — skin,
  tissue, metal, or machine parts as separate layers with parallax depth.
- Dark background, one signal colour per beat, high contrast, phone-readable.
- Bold captions, 2-5 words at a time, synced to the voice, kept clear of
  platform UI edges. One label at a time; captions never repeat the picture.
- Continuous camera: macro push-ins, dives through layers, match cuts and
  object transformations. No static text-only beats, no slide transitions.
- Every beat has a primary motion and a secondary physical motion (tissue
  compresses, a spring loads, particles settle). Fast arrivals may overshoot
  slightly; nothing bounces for decoration.

## Script shape (28s)

1. 0-2s Hook: name the stuck/wrong thing the viewer already feels.
2. 2-6s Reveal: dive inside; show the hidden mechanism or anatomy.
3. 6-14s Pattern: 2-3 quick proof beats or layer-by-layer workings.
4. 14-21s Wrong vs right: grey/manual way fails, correct way works.
5. 21-28s Payoff + one call to action, then loop to frame 1.

Write the voiceover first, count it aloud at natural pace, and cut words
until it fits with breathing room. If a line needs the picture to explain
it twice, rewrite the line.

## Build

1. Storyboard before code: a shot table with start/end, what is on screen,
   what the viewer reads, and how it transitions out.
2. Draw deterministically (Remotion, Canvas, SVG, or Three.js): any frame
   is a pure function of time — no unseeded randomness, no per-frame
   counters that drift.
3. Size parts from real proportions where the subject has them; keep a
   parts list so layers separate and snap back cleanly.
4. Voice first, captions synced to it, soft synced sound effects under the
   voice. No loud hiss, wind noise, or sharp piercing sounds.
5. Contact sheet (1 frame/second) before the full render. Check overlaps,
   clipped text, dead time, and phone-size readability.
6. Full watch-through QA before delivery: hook readable in 1s, reveal by
   ~6s, captions in sync, audio clean, loop seam invisible, exact duration.

## Deliver

Report the file, duration/resolution, and the two weakest moments honestly.
Never trade visual quality for speed without asking the user first.
