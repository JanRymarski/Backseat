---
title: "Day 5: Spotify, Apple Music, and stepping away from VR"
date: 2026-11-28
summary: "The music APIs are mostly closed, and VR keeps creating problems instead of meaning. I'm putting VR aside and starting a concept board."
tags: [research, decision, concept]
bg: desert
---

## What I did

- Researched whether I can use Spotify or Apple Music as the music source.
- Made a decision: **I'm stepping away from VR for now.** First find a concept and a hook that hold up on their own, then pick the medium.
- Started a concept board in FigJam to document every direction, including the ones I set aside, so the reasoning stays visible.
- Wrote a checklist for what makes a good hook: it names a feeling people already know, has a small twist, says what the project is in one line, works without explaining the tech, and a stranger would repeat it to a friend.
- Wrote a third round of concepts without VR, for example:
  - **Backseat kid:** "You never chose the music in the car. It chose you."
  - **Felt, not heard:** "What does a song look like if you can't hear it?"
  - **Every song is a place:** "Every song is a place. This is the map."
  - **Same song, different world:** "Nobody hears the same song."
  - **Forecast:** "Today: 80% melancholy, clearing by the chorus."

## Resources consulted

- Spotify for Developers: the changes from November 2024 that closed audio features (tempo, energy, mood) and audio analysis to new apps, and the stricter development mode rules from February 2026 (Premium account, up to 5 users).
- Apple MusicKit documentation.

## Feedback received

- None today.

## Technologies investigated / benchmarks

| Source | Tempo / mood data | Raw audio | Verdict |
| --- | --- | --- | --- |
| Spotify Web API | Closed to new apps since Nov 2024 | No | Not usable |
| Apple Music (MusicKit) | No | No, and no app on Quest | Not usable |
| My own audio files + librosa | I calculate it myself | Yes | **The way to go** |

## Difficulties / where I'm stuck

- Letting go of VR feels like a step back, because I have a headset and it was the "challenge" part of the project. But honestly, VR was a random challenge I picked, not something I'm passionate about, and there aren't many VR experiences I love.
- The round 3 concepts are stronger as ideas, but they are still ideas *about other people*. None of them is about me.

## Next steps

- Stop inventing concepts and start from what I actually love about music.
