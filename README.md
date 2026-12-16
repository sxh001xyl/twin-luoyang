# Twin Luoyang — 洛阳双城

An original spot-the-difference game for make.fun's "Make the best spot the difference game" bounty.
Two near-identical winter nights in Luoyang; find the seven quiet changes in each of three scenes
(Yingtian Gate in Snow, Lantern Lane, Luo River at Dawn) — 21 differences in all.

## Play
Open `game/index.html` in a desktop browser. No network, no assets, no build step: all art is
hand-placed SVG drawn by the game's own code, sounds are WebAudio beeps.

- Click a difference in either picture; markers appear on both.
- HUD always shows found / remaining counters, timer and score.
- Combo scoring, wrong clicks cost 5 seconds, hint (button or H) costs 15 seconds, R restarts.
- Scene-complete time bonus, final score screen after scene 3.

## Files
- `game/index.html` — the complete game (single file)
- `screenshots/shot1.png` … `shot3.png` — preview renders of the game's own SVG scenes with
  found-markers and remaining counters (retake in Chrome before submitting)
