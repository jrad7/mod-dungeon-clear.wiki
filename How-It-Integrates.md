# How it integrates

This module extends the **mod-playerbots** AI engine without editing a single
playerbots file. It subclasses playerbots' strategy/action/trigger/value classes
and links against them, so it requires a stock, unmodified mod-playerbots
checkout.

mod-playerbots exposes no extension API, so the module reaches in two ways:

1. **Context registration.** It appends its four `DungeonClear*Context` factories
   into the engine's shared context registries on the first world tick (see
   `src/AiObjectContextAccess.h` and `src/DungeonClearModule.cpp`). The contexts
   are private statics in playerbots, reached via a private-access template.
2. **Command + dungeon gate.** It registers a `.dc` `CommandScript`, plus a gate
   that holds one invariant: a bot carries the `dungeon clear` (non-combat) and
   `dungeon clear combat` (combat) strategies exactly while it is on a dungeon or
   raid map. Login and map-change hooks drive it responsively; a throttled
   world-tick sweep is the correctness net, and is what reaches self-bots created
   mid-session and engines rebuilt by a reset. No playerbots config entry is
   needed — see [Configuration](Configuration) for why adding one is harmful.

## The trade-off

Coupling to playerbots' internal class shape instead of a stable API means an
upstream rename of those registries surfaces as a **compile error** here, never a
silent runtime failure — you find out at build time, not mid-clear.

## Note on already-built bots

Contexts register on the first world tick. Bots that already existed before the
module loaded need a reload before the `dungeon clear` chat strategy sticks; a
"DPS-only" symptom is usually a stale engine, not a class gate.
