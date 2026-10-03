**English** | [简体中文](配置文件与重载)

# Files and reload behavior

Paths below are relative to the game/server directory. Use the visual editors to preserve valid IDs and rule formats.

| File under `config/kineticcore/` | Contents |
| --- | --- |
| `spawn_control/globals.toml` | Spawn control globals and profile settings |
| `spawn_control/profile_<n>.json` | Individual spawn profiles |
| `spawn_control/spawn_backup.json` | Spawn scan/restore data |
| `spawner.json`, `spawner_backup.json` | Spawner rules and restore data |
| `entity_modifier.json` | Attribute and status-effect rules |
| `entity_rese.toml` | Encounter-reset switch, radius, and entity rules |
| `break_spawn.json` | Natural block-break encounter rules |
| `dummy_server.toml` | Dummy server behavior and equipment restrictions |
| `dummy_client.toml` | Local combat-display preferences |

`/kt reload` requires permission level 2 and reloads the registered spawn, modifier, and reset configurations. Break-spawn rules use their editor's save/apply flow. A reload does not bypass the modifier restart requirement or retroactively alter existing entities.

For file authors, reset entries use `EntityID;Threshold;RealDeath;PreventedDeath;CancelledDeath`, for example `minecraft:wither;1;true;true;true`. Invalid reset entries and unknown entity IDs are removed when loaded.
