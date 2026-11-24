**English** | [简体中文](配置文件与重载)

# Files and reload behavior

Paths below are relative to the game/server directory. Use the visual editors to preserve valid IDs and rule formats.

| File under `config/kineticcore/entitycontrol/` | Contents |
| --- | --- |
| `globals.toml` | Spawn control globals and profile settings |
| `spawn_profile_<n>.json` | Individual spawn profiles |
| `natural_spawn_backup.json` | Spawn scan/restore data |
| `spawner_rules.json`, `spawner_rules_backup.json` | Spawner rules and restore data |
| `entity_modifiers.json` | Attribute and status-effect rules |
| `entity_reset.toml` | Encounter-reset switch, radius, and entity rules |
| `block_break_spawns.json` | Natural block-break encounter rules |
| `dummy_server.toml` | Dummy server behavior and equipment restrictions |
| `dummy_client.toml` | Local combat-display preferences |

Version 26.11.24 requires KineticCore 26.11.24 or newer. Old flat files and the recognized files under `kineticcore/spawn_control/` migrate individually before loading. Profiles 1–64 become `spawn_profile_<n>.json`; `entity_rese.toml` becomes `entity_reset.toml`. Existing destinations win without replacement, and unknown or conflicting old files remain in place. World saved data is unchanged.

The other renamed flat files are `entity_modifier.json` → `entity_modifiers.json`, `break_spawn.json` → `block_break_spawns.json`, and `spawner.json` / `spawner_backup.json` → `spawner_rules.json` / `spawner_rules_backup.json`. Inside the old `spawn_control` directory, `globals.toml` keeps its name and `spawn_backup.json` becomes `natural_spawn_backup.json`. Dummy configuration filenames stay unchanged inside the new mod directory.

`/kt reload` requires permission level 2 and reloads the registered spawn, modifier, and reset configurations. Break-spawn rules use their editor's save/apply flow. Saving through the modifier editor also refreshes loaded non-player living entities; see [Entity modifiers](Modifiers-and-Encounter-Resets).

For file authors, reset entries use `EntityID;Threshold;RealDeath;PreventedDeath;CancelledDeath`, for example `minecraft:wither;1;true;true;true`. Invalid reset entries and unknown entity IDs are removed when loaded.
