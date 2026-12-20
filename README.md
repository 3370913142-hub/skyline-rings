# Skyline Rings

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

An original flight game for the make.fun bounty "Make the best flight game".
Chase view over a sunset mountain valley: thread the glowing target rings,
watch altitude / speed / heading on the HUD, and line up with the runway
lights. Score, levels, lives, procedural engine and chime sounds, no
external assets, no network requests.

## Play

Open `game/index.html` in a desktop browser (works offline from static files).

- Mouse or arrow keys / A,D — steer and climb/dive
- W / S — throttle up / down
- Space — boost (and start / restart)
- Click — start / restart

Fly through rings to score (closer to centre = more points). Every 5 rings
raises the level. Missing a ring or flying too low costs a life; 3 lives.

## Layout

- `game/index.html` — the whole game (canvas, WebAudio, no libraries)
- `screenshots/` — 1-start, 2-play, 3-end (real renders, `?shot=` modes)
- `main.ts` + `vendor/makefun-game.ts` — make.fun kit handover (unchanged vendor)

MIT licensed. All art, names and sounds are original and procedural.

![rank](https://make.fun/badge/best-flight-game-20261219-1200/3370913142-hub/skyline-rings/rank.svg)
![reward](https://make.fun/badge/best-flight-game-20261219-1200/3370913142-hub/skyline-rings/reward.svg)
