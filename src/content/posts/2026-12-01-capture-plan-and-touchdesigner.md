---
title: "Day 8: Three captures and TouchDesigner"
date: 2026-12-01
summary: "Deciding how to collect data while I paint (no smart brush, just a camera) and choosing TouchDesigner to turn my painting into a visual instrument."
tags: [tech, research, touchdesigner]
bg: ring
---

## What I did

- Explored ways to collect data while painting. The first idea was a **smart brush**: an ESP32 board with a motion and pressure sensor clipped to the brush. It would be a fun hardware challenge, but it adds parts to order, a new failure point, and only one thing a camera can't see: pressure.
- Chose my own **camera-only setup** instead. Per session I capture:
  1. **A video of the whole session:** how I paint over time. How much the canvas changes per second, hand speed and pauses, where I work, and when I go back to mix paint.
  2. **A photo of the palette** with my paint mixes: each mix becomes a colour I can measure (how many, how warm, how light).
  3. **A photo of the finished painting:** colours, contrast, how energetic the brushwork is, and the composition.
  4. Bonus: **the sound in the video.** If the album plays out loud, matching the recording against the album file tells me which second of which track every frame belongs to. Syncing happens automatically.
- Chose **TouchDesigner** as the output: a *visual instrument* made from my painting. The finished painting gives the look, the palette gives the colours, and TouchDesigner's audio analysis makes it move to any song you plug in.
- Made three quick mock-ups of how it could look (made in code with a stand-in painting, not real TouchDesigner renders):

![Three mock-ups of the visual instrument, quiet and on the beat](/Backseat/img/mockups-overview.jpg)

  - **Pixel cloud:** every pixel of the painting becomes a point. Bass pushes bright paint forward, highs make it shimmer.
  - **Palette as brushes:** each paint mix becomes a brush that flows across the screen. Louder music makes longer, faster strokes.
  - **Feedback smear:** the painting smears and tears into slices on every kick.

## Resources consulted

- TouchDesigner's built-in **Audio Analysis** component (Derivative): low, mid, high, kick, snare and rhythm as channels.
- **Audio Analysis 2.0** (Skywalker.Visuals) for beat triggers, and **EssentiaTD** (Darien Brito) for Essentia audio analysis inside TouchDesigner.
- Audio-reactive point cloud tutorials from **Interactive Immersive HQ**, the **Wavefield** TOX (Aristides.Lab), and **Bileam Tschepe (elekktronaut)**'s audio-reactive work.
- OpenCV, MediaPipe hand tracking, and k-means colour clustering in LAB colour space for the analysis side.

## Feedback received

- An important note from my own review: the painting and palette alone only give the *look*, and plenty of people already make audio-reactive visuals. What only I have is **how I react to music while painting**. So the session videos should decide how the instrument moves. If my data shows energy speeds up my strokes, the instrument does the same.

## Technologies investigated / benchmarks

| Option | What it gives | Verdict |
| --- | --- | --- |
| Smart brush (ESP32 + sensors) | Stroke motion and pressure | Optional extra, only if time is left |
| Overhead camera + OpenCV / MediaPipe | Activity, hand speed, where I paint, palette visits | **Core data** |
| Palette photo + k-means (LAB) | My colour mixes | **Core data** |
| Syncing by sound (cross-correlation) | Exact track and second per frame | **Use it** |
| TouchDesigner | Real-time, audio-reactive output | **Output tool** |

- The TouchDesigner pipeline I'm planning: painting photo in through a Movie File In TOP and turned into points, palette colours extracted once with Python and stored as a colour ramp, any song through Audio File In into Audio Analysis, a Lag or Filter CHOP so the movement feels like paint instead of flicker, and Feedback TOP / GLSL for the look.

## Difficulties / where I'm stuck

- TouchDesigner is completely new to me: a node-based workflow, nothing like the code I'm used to. The learning curve is the real challenge.
- The free non-commercial licence has a resolution limit, and TouchDesigner needs a decent GPU. I need to check both.
- Capture problems I expect: glare on wet oil paint, my hand covering the canvas, and keeping the colours true between sessions (I'll use a grey card in every photo).

## Next steps

- Install TouchDesigner and follow an audio-reactive point cloud tutorial, then swap in a painting of mine.
- Do one **pilot session** this week: one album, all three captures, same lamp and phone position. Check glare, hand in the way and sound quality.
- Update my research page and pitch deck with the new concept before the pitch on December 9.
