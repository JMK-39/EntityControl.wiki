**English** | [简体中文](生成规则与群系刷怪表)

# Spawn rules and biome spawn tables

The Spawn Rules page opens separate editors for general spawning and spawners.

- Select entities by name or ID; use `@modid` or `#tag` to narrow searches.
- Enable rule control, then configure individual entities. A separate master switch controls biome-table overrides.
- Allow or block spawn sources, exclude dimensions or limit an entity to selected dimensions, and set entity population limits.
- Natural spawning can be restricted by light, Y height, and distance from players.
- Edit biome entries with a spawn weight and minimum/maximum group size. Weight is relative to competing entries, not an absolute spawn probability.
- Adjust entity categories, category spawn caps, and spawn-rate multipliers.
- Maintain **1–64 profiles**. Reducing the visible profile count hides higher profiles without deleting their files.
- Auto-scan can discover registered living entities; an unknown saved entity ID can be repaired or removed in the editor.

Spawn-source codes used by the rule editor:

| Code | Source |
| --- | --- |
| A | Natural spawning, including structure/patrol-related natural sources |
| B | Conversion, such as curing |
| C | Commands |
| D | Spawn eggs, buckets, and dispensers |
| E | Spawners |
| F | Summoned mobs, such as golems |
| G | Events and reinforcements |

For example, to remove natural zombie spawns while keeping spawn eggs available, enable zombie control and block source **A**, then save. The force-disable option is broader than a natural-spawn restriction. Saved rules affect subsequent checks; they do not remove existing mobs.
