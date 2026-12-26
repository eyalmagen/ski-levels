# Ski Run level tuning

`levels.json` is downloaded by the Ski Run app (from `https://eyalmagen.github.io/ski-levels/levels.json`).
A new file reaches players on the **second launch** after publishing: the app saves it on one launch and
uses it from the next, so a level never changes while someone is playing it. No network, or a broken file:
the app keeps the last good copy, or the built-in levels.

**Before every push**, check the file from the game repo (it runs the fairness bot over all 200 levels):

    dotnet run -c Release --project tools/LevelCheck -- ../ski-levels/levels.json

## Format

```json
{
  "format": 1,
  "version": "free text, shows in logs",
  "debug": false,
  "testers": ["1A2B3C4D"],
  "adTesters": ["5E6F7A8B"],
  "global": { "targetFractionLast": 0.88 },
  "stages": { "3": { "density": 1.1 } },
  "levels": { "37": { "target": 0.05, "barriers": 1 } }
}
```

Any key can be left out; missing = the built-in value. A file with an out-of-range value or a typo is
rejected whole.

### debug and testers (app builds from 2026-12-26)

Debug opens every level on the map and every piece of clothing. It applies as soon as the app has downloaded the
file (no second launch): wait up to 10 minutes after a push, open the app, open the map.

| key | meaning |
|---|---|
| debug | true = debug for **every player** who has the app. Must be false (or gone) once the game is public. |
| testers | debug only on these phones. The code is in the app: Settings, next to the version number. |

A level passed in debug counts, so that phone's progress jumps ahead.

### adTesters (app builds with the money pilot, from 2027)

A separate list of the same codes, for trying ads and purchases. These phones get Google's fake test ads (never the
real ones) and an ad after every run, and Settings shows a `test ads` line with the consent answer. It unlocks
nothing: `testers` and `debug` open all clothing, which would leave nothing to unlock by watching an ad. `debug`
never turns anyone into an ad tester.

This repo is public: anyone can read it, only its owner can change it. Never put a password or a key in it.

### global (all levels)

| key | built-in | range | meaning |
|---|---|---|---|
| targetFractionFirst / Last | 0.62 / 0.86 | 0.3..0.95 | pass target as a share of the level's max points, level 1 -> 200 |
| easyTargetCut | 0.12 | 0..0.3 | how much lower the target is on levels 1-10 |
| star2Factor / star3Factor | 1.15 / 1.35 | 1..1.6 / 1..2 | star thresholds = target x this (3 stars capped at 97% of max) |
| starTrickShare | 0.5 | 0..0.9 | 3 stars also ask this share of the near-miss + air-trick caps on top (app builds from 2026-12-11) |
| densityBoost | 1.3 | 0.3..3 | obstacle density on all non-Jumps levels |
| barrierBase, barrierPerLevels, barrierMax | 1, 45, 6 | | must-jump barriers = base + level / perLevels, at most max |
| avalanchePaceFirst / Last | 0.9 / 0.95 | 0.6..1.2 | avalanche speed, level 1 -> 200 |
| slidePace | 0.75 | 0..1 | slow-slide speed on ordinary slide levels (2-3 per mountain); 0 = no slides (app builds from 2026-12-11) |
| raceSlackFirst / Last | 1.15 / 1.04 | 1..1.4 | rival finish time = fairness bot time x this on race levels, level 1 -> 200 (app builds from 2026-12-11) |
| gustStrength | 3.5 | 1..6 | blizzard squalls: peak crosswind push (m/s²); a full gust drifts the skier about 0.6 x this m/s sideways (app builds from 2026-12-11) |
| squallSight | 0.7 | 0.4..1.3 | blizzard: how far ahead the whiteout lets you see, in seconds of skiing (never under 11 m) |
| squallSpacing / squallLength | 170 / 70 | 100..400 / 40..100 | blizzard: metres between squall starts (x1..1.3) and the longest squall (shortest is 40 m) |
| reactionTime | 0.5 | 0.2..1 | blizzard: the fairness bot reacts to a gate this long after the whiteout shows it |
| blizzardTargetCut | 0.5 | 0..1 | blizzard: share of the red/gold gate points hidden by the whiteout left out of the target (stars keep them) |

Not level difficulty, also in global (app builds from 2026-12-26):

| key | built-in | range | meaning |
|---|---|---|---|
| steerSpan | 350 | 250..480 | half the steering bar: smaller = full turn closer to the middle |
| maxTurnRate / turnAccel | 230 / 1500 | 170..300 / 900..2400 | how fast she turns, and how fast the turning builds up (degrees) |
| steerGain / edgeGrip / carveRate | 8 / 23 / 13 | 5..12 / 16..32 / 8..18 | how eagerly she follows the finger |
| ropeCrashSpeed | 5.5 | 3.5..12 | hitting the rope harder than this (m/s) is a fall |
| stumbleTree / stumbleLow | 2.4 / 3.2 | 1.2..5 / 1.6..6 | hitting a tree / rock slower than this is only a stumble |
| adFirstLevel / adFirstFreeRuns | 8 / 5 | 2..200 / 1..100 | no full-screen ads below this level / before this many Free Ski runs |
| adRunsBetween | 4 | 1..50 | run ends between two ads (4 = at most every 5th) |
| adMinGapSeconds / adSessionGrace | 150 / 120 | 30..3600 / 0..3600 | least time between ads / no ads this long after opening |
| coachedRuns / coachedLevels | 3 / 3 | 0..20 | coaching hints for the first runs / levels |
| rewardUnlocksPerDay | 1 | 0..10 | clothing pieces a player may unlock a day by watching an ad; 0 = none (app builds with the money pilot) |

The steering and crash keys change how winnable levels are: always run the check before pushing them.

### stages ("1".."10") and levels ("1".."200")

| key | default | range | meaning |
|---|---|---|---|
| target | 0 | -0.3..0.3 | added to the target fraction (0.05 = target and stars +5% of max points) |
| density | 1 | 0.2..3 | obstacle multiplier (this reshapes the course, so gates and targets move too) |
| barriers | 0 | -6..6 | must-jump barriers added (level 4+, not on avalanche runs) |
| avalanche | 1 | 0.6..1.3 | avalanche (and slow slide) speed multiplier |
| race | 1 | 0.8..1.3 | rival slack multiplier on race levels (above 1 = slower rival) |
| gust | 1 | 0.5..1.5 | blizzard gust strength multiplier (blizzard levels only) |

A level gets its mountain's tweak and then its own: target and barriers add, density, avalanche, race and gust multiply.
Mountains: 1 Zermatt, 2 Aspen, 3 Whistler, 4 Chamonix, 5 Niseko, 6 Mount Fuji, 7 Portillo, 8 Kilimanjaro, 9 Denali, 10 Everest.
