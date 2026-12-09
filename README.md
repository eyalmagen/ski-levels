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
| densityBoost | 1.3 | 0.3..3 | obstacle density on all non-Jumps levels |
| barrierBase, barrierPerLevels, barrierMax | 1, 45, 6 | | must-jump barriers = base + level / perLevels, at most max |
| avalanchePaceFirst / Last | 0.9 / 0.95 | 0.6..1.2 | avalanche speed, level 1 -> 200 |

### stages ("1".."10") and levels ("1".."200")

| key | default | range | meaning |
|---|---|---|---|
| target | 0 | -0.3..0.3 | added to the target fraction (0.05 = target and stars +5% of max points) |
| density | 1 | 0.2..3 | obstacle multiplier (this reshapes the course, so gates and targets move too) |
| barriers | 0 | -6..6 | must-jump barriers added (level 4+, not on avalanche runs) |
| avalanche | 1 | 0.6..1.3 | avalanche speed multiplier |

A level gets its mountain's tweak and then its own: target and barriers add, density and avalanche multiply.
Mountains: 1 Zermatt, 2 Aspen, 3 Whistler, 4 Chamonix, 5 Niseko, 6 Mount Fuji, 7 Portillo, 8 Kilimanjaro, 9 Denali, 10 Everest.
