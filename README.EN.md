Русский: [README.md](README.md)

# gwd_radiation_zones — "Radiation Zones"

A GlobalWar addon: after a surge on open levels radioactive spots are left near smarts. Lua script, config, strings
and options only; no base files are replaced or patched. Needs the library addon `gwd_zones` (`depends`).

## How it works

- On `surge_on_end(kind = "surge", skipped = false)` on a level of the white list (`[settings] levels` in
  `gwd_radiation_zones.ltx`) N spots are queued (the queue is kept in `addons.state`).
- One spot per check (every 1.5 s, no hitch): the type by the weights of `[types]` and the "strength" option
  (`zone_radioactive_*` / `zone_field_radioactive_*`, radius within the set limits); the point lies on a 30-90 m ring
  around a random anchor smart, on the navigation mesh of the level.
- A point is rejected if it is closer than `min_dist_actor` to the player, closer than `safe_radius` to a base
  (`smart.props.base > 0`), a smart of `exclude_smarts` or an online trader, closer than `smart_clear` to the centre of
  any smart, closer than `zone_gap` to another spot. 40 tries per spot; no point - the try is spent, the queue does
  not hang.
- A spot is made by `gwd_zones.create` (a server zone object + a sphere through `stpk_utils.set_anom_zone_data` in the
  same frame). The engine does the damage and the protection of the suit/helmet.
- Life time: `lifetime_hours` game hours or (option) until the next surge starts - `surge_on_start` removes all spots
  of this addon.
- A wave lives only on the level it was queued on: left the level - the rest of the queue is dropped.
- **Switching the addon off does not remove the zones.** Remove: the console command `gwd_radiation_zones_purge` (or
  `gwd_zones_purge gwd_radiation_zones`). Test: `gwd_radiation_zones_spawn [N]` queues N spots on the current level.
- **Unload.** `on_unload` removes the subscriptions and the commands; the addon sets no timers, hooks or `data_bus` keys.

## Options (tab "Radiation Zones", order 988)

| Option | Default | Meaning |
|---|---|---|
| Enable | yes | the addon works |
| Spots per surge | 4 (1-12) | |
| Max per level | 10 (1-30) | |
| Life time, h | 30 (1-96) | game hours |
| Not closer to the player, m | 50 (10-200) | |
| Strength | 1 (0-2) | 0 weaker, 1 mixed, 2 stronger |
| Warning | yes | a notification after a surge |
| Clear at the next surge | yes | |

## Marks and message

- **Message on entering** (option, on by default): a notification when the player steps into a spot (checked every 1.5 s).
- **PDA map marks** (option, off by default): the plain base mark `treasure` on the server object of the spot; no own
  mark types, the marks are not kept in the save - they are put again after a load or a level change and taken back
  when the spots are removed (surge, console) and in `on_unload`.
- **Spot strength.** The engine rolls the strength in 0..`max_start_power` of the section, so the addon passes it
  itself: `max_start_power * (share .. 1)`; the lower share is `[settings] power_frac_min` in the ltx for the modes
  weaker / mixed / stronger (0.3 / 0.5 / 0.75).
- **Traders.** The safe radius takes into account online NPCs of class `script_trader` and stalkers whose profile
  community is `trader`. Traders that are not online are not seen - the "base" rule (`smart.props.base > 0`) covers them.

## Not done (later)

A dosimeter sound on entering, spawning "along routes", surges that passed without the actor (queues per level), rain
washing spots away, weakening of radiation by masks.