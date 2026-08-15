# Configuration

All options live in `conf/mod_dungeon_clear.conf.dist` (copy to
`mod_dungeon_clear.conf` to change them). That file is the authoritative
reference — each option has a full description inline. This page groups the
options and explains the parts worth knowing before you touch them.

## Live, per-run overrides from the addon

Most `DungeonClear.*` options can be overridden **live, per run** from the
companion addon's Settings panel — no server restart, no config reload, and
without anyone needing to see the server's config. Overrides are keyed to the
leader tank's run and reset when the clear ends. The `.conf` value is the
baseline; the addon set/reset/sync verbs push per-run overrides on top.

## Commonly tuned

| Option | Default | What it does |
|---|---|---|
| `DungeonClear.LootMinQuality` | `0` | Skip corpses whose best item is below this rarity (0 = loot everything). |
| `DungeonClear.IgnoreChests` | `1` | Don't path to gameobject chests. |
| `DungeonClear.RestHealthPct` | `0` | Rest target HP%. `0` inherits playerbots' `AlmostFullHealth`. A non-zero value both raises the rest gate and drives bots to eat up to it. |
| `DungeonClear.RestManaPct` | `0` | Rest target mana%. `0` inherits playerbots' `HighMana`. |
| `DungeonClear.PullDynamicMaxLeeroyMobs` | `5` | Dynamic-mode ceiling — see [Pull Modes](Pull-Modes). |
| `DungeonClear.PullCombatSpread` | `6.0` | Dynamic-mode combat-drift trim — see [Pull Modes](Pull-Modes). |
| `DungeonClear.PartyMaxSpread` | `25.0` | How far the party may trail the tank. |
| `DungeonClear.CombatRegroup` | `1` | Pull stranded healers/DPS back to the tank in combat. |

## Advanced-pull tuning

`PullSetback`, `PullCampSafeRadius`, `PullMaxDrag`, `PullSafetyHpPct`,
`PullCommitRangeFloor`/`Cap`, `PullPlayerReleaseDelay`, `PullPetReleaseDelay`,
`PullDynamicPartyLag` — geometry and timing of the camp/tag/drag maneuver. See
[Pull Modes](Pull-Modes) for what the camp/drag flow does.

## Pathfinding & engagement

`AsyncPathfinding`, `PathCenterEnable`, `PathWallClearance`, `PathCenterMaxPush`,
`PathCenterSmoothIters` (route centering); `WaterPathCost`, `MagmaPathCost`,
`SwimEnable`, `SwimMaxRange` (water/swim legs); `DynamicAggroRange`,
`AggroRangeMargin`, `BossEngageRangeFloor`/`Cap`, `TrashWidthFloor`/`Cap` (engage
distances). These default sensibly — leave them unless you're debugging behaviour.

## Diagnostics

`PreventBotRelease`, `RecordDecisions` (writes
`dungeonclear_decisions.jsonl`), and the `Appender.DungeonClear` /
`Logger.playerbots.dungeonclear` log channel (plus a `.pull` sub-channel for the
advanced-pull maneuver).

## mod-playerbots settings that affect runs

The rest gate tracks playerbots' own eat/drink thresholds
(`AiPlayerbot.AlmostFullHealth`, default `85`; `AiPlayerbot.HighMana`, default
`65`) automatically, so the tank pulls as soon as the party finishes resting —
**no playerbots config change is required.** A few ranges also matter:

- `AiPlayerbot.LootDistance`
- `AiPlayerbot.ReactDistance` (pull range)
- `AiPlayerbot.SightDistance` (target scan)
- `AiPlayerbot.FollowDistance`

## Do not put the DC strategies in playerbots.conf

The module needs **no playerbots strategy configuration at all**. Its two
strategies — `dungeon clear` (non-combat engine) and `dungeon clear combat`
(combat engine) — are installed on a bot the moment it steps onto a dungeon or
raid map and stripped again when it leaves. Three drivers keep that true: login,
map change, and a throttled world-tick sweep. The sweep is what covers self-bots
created in place and any group / talent / LFG change or `.playerbots reset` that
rebuilt the engines mid-run.

Older README versions asked you to add `AiPlayerbot.NonCombatStrategies =
"+dungeon clear"` (plus the `RandomBot` twin). **That step is obsolete — delete
it if you copied it.**

> **Never add either strategy name to a playerbots strategy list** —
> `AiPlayerbot.CombatStrategies`, `NonCombatStrategies`, their `RandomBot*`
> twins — and never `co +dungeon clear` in chat. Both names live in one shared
> registry that both engines consult, so a name in the wrong list instantiates
> the strategy in the wrong engine. The DC non-combat relevance ladder sits above
> the entire stock rotation band, so a bot carrying `dungeon clear` in its
> **combat** engine follows and holds through every combat tick and never casts —
> the "DPS just stands there" of
> [issue #18](https://github.com/jrad7/mod-dungeon-clear/issues/18). Playerbots
> stores the combat list per character GUID in `playerbots_db_store` and replays
> it after every reset, so the bad entry outlives config fixes, relogs and
> resets. The module strips such strays on every reconcile, but a config line
> re-adds one on each rebuild.
