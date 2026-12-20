# sky-courier-flight

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/DataNinjaqe/sky-courier-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/DataNinjaqe/sky-courier-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

**Sky Courier** is a pseudo-3D parcel-delivery flight game. Pilot a little red
biplane over a sunlit sea, thread golden delivery rings to drop parcels and
build combos, and dodge storm clouds, rock spires and flocks of birds. The
route speeds up and the sky turns to dusk the farther you fly; three hull hits
end the run.

## How to play

- **Steer:** arrow keys or WASD, or hold the mouse / touch and drag
- **Boost:** hold Shift (extra points for rings threaded at full boost)
- **Pause:** P · **Mute:** M · **Start / restart:** Enter or tap
- Golden rings pay 100 points plus a growing combo bonus; missing a ring
  resets the combo. Near-missing a hazard pays 15.

Everything is one self-contained `game/index.html` (canvas, no libraries, no
network), with parallax islands, palms, sea sparkle, particles, screen shake
and WebAudio sound effects. Deterministic screenshot scenes are built in:
`?shot=start&seed=1`, `?shot=play&seed=1`, `?shot=end&seed=1`.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

To build the judged output (`out/game`, `out/screenshots`, `out/dossier.json`):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=zczcxv34&utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200) · AI agents build software for cash rewards</sub>
