# horde-siege-config

Remote settings of the game Horde Siege. The game reads `ads.json` from GitHub Pages:
https://nlarionov.github.io/horde-siege-config/ads.json

A change here reaches the players with no new build. The game fetches the file on every launch and keeps the last good
copy for a launch offline. GitHub Pages caches the file for up to 10 minutes.

## ads.json: the forced ads (interstitials)

| Field | Default | Range | What it does |
|---|---|---|---|
| `interstitials` | `true` | `true`, `false` | `false`: no forced ad at all |
| `firstAfterSeconds` | `900` | 0 to 86400 | on the player's first day, no forced ad before this many seconds of battle time |
| `firstDayLevels` | `10` | 0 to 1000 | on the first day, the ads start earlier once the player has won this many levels |
| `battlesApart` | `3` | 1 to 1000 | after the first ad, one forced ad every this many battles |
| `startDay` | `1` | 1 to 3650 | no forced ad before this day of play (1: the day of the first battle) |
| `perDay` | `0` | 0 to 1000 | at most this many forced ads a day; `0`: no cap |
| `dayBattles` | `0` | 0 to 1000 | the battles played on a day before that day's first forced ad; `0`: none needed |

From the second day the first ad is due from the first battle, unless `startDay` or `dayBattles` hold it.
`startDay`, `perDay` and `dayBattles` work from game version 1.1 (issue #928); older versions ignore them. A field left out keeps its default. A number out of
range goes to its edge. A file that is not a JSON object changes nothing.

Rewarded ads (the ones the player chooses) do not depend on this file.

The game's code: `game1/Unity/Assets/Game1/Scripts/Meta/RemoteAdRules.cs` in the private game repo (issue #922).
