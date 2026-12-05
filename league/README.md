# Weapon Royale league

`season1.json` is the full league state: every fighter's level, XP and career stats, every episode's seed, match stats and supporter counts. It is updated and committed once per episode, so every change is public.

## How a fighter gains XP
| Source | XP |
|---|---|
| Win | 100 |
| Each knockout | 40 |
| 2nd / 3rd / 4th / 5th / 6th place | 50 / 35 / 25 / 15 / 10 |
| Damage dealt | 0.05 per point |
| Supporters | 10 x the square root of the number of supporters |
| Catch-up | fighters below the average level get +25% match XP |

Supporters: comment a fighter's name or emoji on any reel of an episode. Each account counts once per video, and only its first comment that names a fighter counts. All 7 reels of an episode count.

## Levels
Level 2 at 100 XP, then each level costs 50 more than the last (100, 150, 200...). Cap: level 10.
Each level above 1 gives +3% max HP and +3% damage.

## Order of updates
1. The previous battle's results become XP (only after its videos are public).
2. Supporters from the previous episode's comments are counted.
3. Levels are recalculated.
4. The next battle's seed is computed from the season, episode number and a hash of this file. It is never hand-picked.

## Seasons
10 episodes per season. The champion is crowned, levels reset, and the rules may be adjusted for the next season.

Season 1, Episode 1 was simulated before the league existed (all fighters level 1, seed chosen by hand). Every battle from Episode 2 on uses the seed rule above.
