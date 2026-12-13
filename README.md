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
  "global": { "targetFractionLast": 0.88 },
  "stages": { "3": { "density": 1.1 } },
  "levels": { "37": { "target": 0.05, "barriers": 1 } }
}
```

Any key can be left out; missing = the built-in value. A file with an out-of-range value or a typo is
rejected whole.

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
