# best-kart-racer-game-20261222-1600

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/ddsopian018-hue/best-kart-racer-game-20261222-1600/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/ddsopian018-hue/best-kart-racer-game-20261222-1600/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

**Comet Kart GP** — a complete kart racer in one self-contained HTML file: **8 racers**
(you start 8th against 7 named AI rivals with rubber-banding, slick-dodging and item use),
**3 laps** on a spline circuit with red/white kerbs, a checkered start line, grandstand with
crowd, banners, tire stacks, tents and 200+ trees; **4 items** from rainbow ? boxes
(Turbo, Oil Slick, Bubble Shield, homing Seeker Rocket) with a position-weighted roulette;
**drift boost** (hold Shift through a corner, charge blue → orange, release to launch);
**4 boost pads**, off-track grass slowdown, wrong-way warning, kart-to-kart bumps, skid
marks and particles. Full race arc: attract-mode title screen, countdown grid start, live
position/lap/standings HUD, minimap with all 8 karts, speedometer, lap timing, final-lap
callout, and a finish podium with trophy, full standings and confetti. Generated WebAudio
engine hum plus countdown, pickup, boost, hit and fanfare effects; pause (P), mute (M),
restart (R), touch buttons, and an autopilot demo (`?demo=1`). No libraries, no network,
no build step — every pixel and sound is drawn/synthesised in code.

Controls: arrows/WASD drive, Space uses the item, Shift drifts.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Hand it in the way the grader does:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=15w4cn26&utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
