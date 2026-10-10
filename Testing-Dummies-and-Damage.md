**English** | [简体中文](测试假人与伤害显示)

# Testing dummies and damage display

- Craft **Testing Dummy** in a crafting table using a vertical column: **hay block / armor stand / hay block**. Hold it and right-click a block to place it in a clear space.
- **Sneak + left-click with an empty main hand** recovers the dummy directly into that hand. Equipment, Curios accessories, attributes, creature category, damage settings, and custom name are retained. This action does not deal damage. A recovered dummy item is consumed when placed, including in creative mode, to prevent duplicating stored equipment.
- Jade shows both the right-click editor action and the left-click recovery action when installed.
- `/kt dummy spawn` places a dummy at the block you are looking at, or in front of you, and loads your saved preset.
- **Sneak + right-click with an empty main hand** opens the dummy editor. Configure equipment, attributes, creature type, and whether hits reduce health; Curios adds accessory editing when installed.
- The equipment and player inventory keep their built-in slot textures. The separate accessory grid uses checkerboard slots with full-size icons and two-pixel gaps; scroll to reach additional slots.
- Dummies have 16 accessory slots by default: one base slot plus 15 extra slots. Adjust **Extra Curio Slots** to change the extra count.
- Existing configurations retain their saved extra-slot value; use 15 for a total of 16 slots.
- Combat displays include floating damage numbers, damage source/type, total damage, hit count, DPS, average DPS, and a death summary. Dummy panel text size (0.1–3.0×, default 1.0×) affects only the dummy overhead panel. Floating damage numbers on other mobs retain their separate Particle Scale setting.
- Dummies enter standby when no players are nearby; server options control detection range, data broadcast range, update intervals, and disallowed equipment.
- `/kt dummy help` shows the commands. `/kt dummy clear` removes **all loaded testing dummies in the command's current dimension**.

The dummy command branches do not add an operator-level requirement. Treat their availability separately from the administrator-only rule editors.

- Open **Dummy Display (Client)** to adjust **Damage Number Distance** in game. Default: **64 blocks**; range: **1–1024 blocks**. Save to apply immediately to both floating and cumulative damage numbers. The setting does not change the dummy overhead panel, server broadcast range or entity tracking distance: the target must already be loaded on your client.

- Configuration-menu values include hover explanations. Hover a label or control to read what it changes.

The dummy accessory editor's Back button is at the upper left, matching the return position used by the other Entity Control editors.
