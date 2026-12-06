# FurnitureFuel Architecture

## Summary

FurnitureFuel makes every placeable light from Aoldri's Hideout Furniture run without fuel: the Metal Torch, the Gas Lamp and its variants, and the Light Altar.
It ships one full-file replacement of Hideout Furniture's light binder, `bind_light_furniture.script`, which sets the binder's `infinite_fuel` flag on every lamp it binds.
The rest of the binder keeps Hideout Furniture's behavior: the switch, the sounds, the particles and the flicker.
It acts on X-Ray through each lamp's hanging-lamp light, from the object binder's update, which the engine calls for every online lamp.
It builds on xlibs for the logger, the game clock and the MCM config, and on Hideout Furniture for the binder base and the per-object data.

```
Hideout Furniture item (script_binding = bind_light_furniture.init)
  -> X-Ray object binder -> placeable_light_wrapper:update -> the hanging lamp on or off, sound, particles, flicker
```

## Glossary

- Light binder: `placeable_light_wrapper`, the class `bind_light_furniture.init` binds to each placeable light. It extends Hideout Furniture's `bind_hf_base.hf_binder_wrapper`.
- Object record: the per-object table in Hideout Furniture's `hf_obj_manager`, read with `get_data(id)` and written with `update_data(id, t)`. It holds `is_on` and `condition`.
- Fuel: `self.fuel`, the lamp's charge from 0 to 1, seeded from the record's `condition` and written back to it on each update.
- Fuel duration: `fuel_duration` in the item's section, in hours, the time a full charge lasts in Hideout Furniture.
- Infinite fuel: `self.infinite_fuel`. While true, the update skips the drain.
- Flicker: the colour animator `light_flicker` on the lamp, set while `need_flicker` answers true.

## Core model

- The base binder drains a lit lamp's fuel by the game seconds since its last update over `fuel_duration` x 3600. At 0 it turns the lamp off.
- FurnitureFuel sets `infinite_fuel = true` in `placeable_light_wrapper:__init` for every lamp, world-placed or player-placed.
  With the flag set, the drain branch never runs, and a lamp stays lit for as long as its switch is on.
- A lamp that reached 0 fuel before the mod was installed keeps condition 0, and the update keeps it off.

## Principles

- Smallest change to the base binder. The replacement keeps the base logic, and it changes the fuel flag, the game clock read through `xtime`,
  the split of the switch handling into `_on_turn_on` and `_on_turn_off`, the logger with the presence check, and the MCM log options.
- Inert without the base. The file returns at load with a WARN line when `bind_hf_base` or `hf_obj_manager` is missing, and without Hideout Furniture no item binds to it.
- No state in the mod. The lamp's switch and charge live in Hideout Furniture's object record.

## Boundaries

```
xray-monolith (C++): the object binder, the hanging-lamp light, sound_object, particles_object, level.iterate_nearest
  -> Hideout Furniture: bind_hf_base.hf_binder_wrapper (the binder base), hf_obj_manager (the object records)
    -> FurnitureFuel: bind_light_furniture (the binder), ff_mcm (the MCM page)
xlibs: xlog (the logger), xtime (the game clock), xmcm (the config), the gate's dependencies
```

- The binder reads and writes the lamp only through the engine's hanging-lamp light and the object record.
- `ff_mcm` holds no gameplay setting.

## Container: the MCM tree

The container level is the MCM tree in `ff_mcm.script`, one tab with one page.

```
tab              page              module                  trigger
FurnitureFuel    Development       ff_mcm, the binder      on_option_change, actor_on_first_update
```

## Runtime

```
X-Ray, each online lamp's binder update: placeable_light_wrapper:update -> hf_binder_wrapper.update -> the death callback set
  -> the record's is_on -> the lamp on or off -> on a change _on_turn_on or _on_turn_off -> the humming fade-in
  -> need_flicker -> the colour animator set or reset -> particles at bone_light -> the drain skipped -> save_data writes condition
placeable_light_wrapper:__init at bind: the sound and particle paths from the section -> infinite_fuel = true -> a 0 s time event runs turn_off_lamp
bind_light_furniture.on_game_start: the MCM log options -> the version line; again at actor_on_first_update and on_option_change
_ff_init.on_game_start: the xlibs and modded exes asserts -> the platform line to xray_*.log -> the update checks -> the trace on the tick after the first frame
```

- `need_flicker` answers true during an emission or a vortex (`level_environment.get_light_flicker`).
  It also answers true with a live poltergeist or controller within 15 m of the lamp, found by `level.iterate_nearest`.
- `turn_off_lamp` turns the lamp off one tick after binding when its record says off. It returns true, which ends the time event, only once it finds the lamp.

Lifecycle of a binder:
- Born at bind with `infinite_fuel = true` and the fuel from the record.
- `net_destroy` writes the record, stops the humming and the particles and drops the lamp's `lights` entry. The death callback stops the humming and drops the entry.

## Rules and invariants

- Every lamp the binder binds has infinite fuel.
- This file wins the `bind_light_furniture.script` slot over Hideout Furniture's copy and every other copy. It loads after them.
- The binder update runs `need_flicker`, a 15 m `level.iterate_nearest` scan, on every update of every online lamp, as the base binder does.
- Absent by design: a fuel item, a refuel action, a config file, saved state.

## Development

The Development page holds the log level, the flush switch and the version footer.

- `furniturefuel.log`: the `FurnitureFuel` logger, created by `bind_light_furniture.script` and by the gate `_ff_init.script` under the same name.
  Its level follows the MCM Log level, WARN by default, applied through `log.apply_options(ff_mcm.get_config, "log_level", "log_flush")`. Until MCM applies it, the logger runs at DEBUG.
  At WARN it records the warning when Hideout Furniture is missing. INFO adds the version line and the gate's platform line, and DEBUG adds the update checks.

## Hooks

The mod consumes no engine hook. It runs on the object binder, which the item's `script_binding` names, and on `CreateTimeEvent`.

## Extension points

The binder is a full file. A change to the light behavior is a change to `bind_light_furniture.script`, and it offers no interface to other mods.

## Cross-cutting

- Compatibility floor: `_ff_init.script` asserts xlibs 1.10.1 or later and the modded exes, demonized 20250908 or later or AOEngine, at boot. `_ff_manifest.script` holds the identity.
- Load order: after Hideout Furniture and every mod that ships `bind_light_furniture.script`.
- Persistence: FurnitureFuel saves nothing. The switch and the charge are Hideout Furniture's object record.

## File and config layout

```
FurnitureFuel/gamedata/
  scripts/
    bind_light_furniture.script   the light binder, replacing Hideout Furniture's
    ff_mcm.script                 the MCM page
    _ff_manifest.script           identity (name, version, xlibs)
    _ff_init.script               the dependency gate and the compatibility floor
  configs/text/eng, text/rus      the MCM strings
```
